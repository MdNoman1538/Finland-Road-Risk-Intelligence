# 2026-11-28: The API on Vercel

## What and why

The owner asked for Vercel hosting next to Render. Only the **API** moves: the Streamlit dashboard
cannot run on Vercel. Streamlit keeps a WebSocket open to every browser on a long-running server,
and Vercel runs short functions per request. Render keeps serving the dashboard (and the API, until
the owner decides).

Everything lives in `deploy/vercel/` (see its README). The repository's `src/` stays the only place
code is written: the Vercel build copies the four modules the API imports.

## Two platform constraints, and how they were met

1. **Size.** A Python function may be at most 500 MB uncompressed. The full dependency set
   (Streamlit, scikit-learn, SciPy, PyArrow, pandas) is close to that by itself. The API imports only
   DuckDB, FastAPI and Pydantic, so `deploy/vercel/requirements.txt` is compiled from those three
   with the main lock as constraints (`uv pip compile -c ../../requirements.txt`). The versions are
   identical to Render's, and a different file means the two cannot drift silently.
2. **Read-only home directory.** DuckDB installs extensions into `~/.duckdb` by default, which cannot
   be written on Vercel (known issue #1 is the same failure from the other side). The build installs
   the spatial extension into the bundle. `src/core/db.py::connect_spatial` now reads
   `ROAD_RISK_DUCKDB_EXTENSIONS` when no directory is passed. Test first:
   `tests/test_spatial_extension.py::test_extension_directory_can_come_from_the_environment`
   failed before the change and passes after it.

## Measured

Local rehearsal on 2026-11-28, with a fresh Python 3.12 venv and `HOME` set to a read-only folder:
- packages 61 MB, database 41 MB, spatial extension 77 MB
- `/health` → `{"status":"ok","accidents":180734}`
- `/api/v1/risk/point` (Oulu, 250 m) → 95 accidents, score 57.8, HIGH
- nothing was written to the read-only home directory

Not yet measured: a real Vercel build and its cold-start time. The extension is built for the
build machine's platform (linux x86_64, the same as the runtime), and that path has not run yet.

## Open

- Whether to retire the Render API once Vercel has run for a while (an ADR then).
- The learning site needs a tool card for Vercel at the next sync.

## The dashboard on Streamlit Community Cloud

Vercel cannot run Streamlit: it needs a long-running server and a WebSocket per browser. The owner
chose **Streamlit Community Cloud** for the dashboard. Community Cloud has no build step and no
`PYTHONPATH` setting, so `streamlit_app.py` (the root file name Community Cloud looks for first) puts
the repository on `sys.path`, fetches the pinned database once per server (`st.cache_resource`, so two
first visitors don't both download), and runs `src/ui/app.py` unchanged.

Measured from a clean worktree (no database, no `PYTHONPATH`): the database downloaded on first
start (42,479,616 bytes, as pinned), and `AppTest` ran the dashboard with no exceptions, showing the
Oulu default at 57.8 / 100, HIGH, 95 crashes. `tests/test_dashboard.py::test_streamlit_cloud_entrypoint_runs_the_dashboard`
keeps it covered. Dead end: headless Chrome's `--dump-dom` doesn't wait for Streamlit's WebSocket, so
it showed an empty page even though the app worked. `AppTest` is the right tool for this check.
