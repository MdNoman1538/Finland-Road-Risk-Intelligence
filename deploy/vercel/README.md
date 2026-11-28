# Road Risk API on Vercel

The FastAPI service (`src/api/main.py`) as a Vercel Python function. The Streamlit dashboard stays on
Render (`render.yaml`): Streamlit needs a long-running server with a WebSocket per browser, and Vercel
runs short request-response functions.

## Why a separate folder

Vercel installs the dependencies it finds in the project folder. The repository's `pyproject.toml`
includes Streamlit, scikit-learn, SciPy and PyArrow, which together come close to Vercel's 500 MB
limit for a Python function. This folder needs only what the API imports:

| File | Purpose |
|---|---|
| `requirements.in` → `requirements.txt` | DuckDB, FastAPI, Pydantic, compiled against the main lock (same versions as Render) |
| `build.py` | Copies `src/{core,scoring,i18n,api}`, fetches the pinned DB (ADR-0007), installs the spatial extension into `duckdb_extensions/` |
| `app.py` | Entrypoint; points `ROAD_RISK_DUCKDB_EXTENSIONS` at the bundled extension (the home directory is read-only on Vercel) |
| `vercel.json` | Runs `build.py`; function settings |

Measured in a local rehearsal (2026-11-28, Python 3.12, `HOME` made read-only): packages 61 MB,
database 41 MB, spatial extension 77 MB (macOS build; Linux is similar). `/health` returned
`{"status":"ok","accidents":180734}`.

## Set up (once)

1. Vercel → **Add New → Project** → import `Finland-Road-Risk-Intelligence`.
2. **Root Directory:** `deploy/vercel`. Keep **Include files outside the root directory in the Build
   Step** enabled (build.py copies from the repository root).
3. Framework preset: **Other** (or FastAPI). Leave the build and install commands to `vercel.json`.
4. Deploy. Check `https://<project>.vercel.app/health` and `/docs`.

## Rehearse locally

```bash
cd deploy/vercel
uv venv -p 3.12 .venv-vercel && VIRTUAL_ENV=.venv-vercel uv pip install -r requirements.txt uvicorn
.venv-vercel/bin/python build.py
.venv-vercel/bin/uvicorn app:app --port 8000
```

After a DuckDB upgrade in the main lock, regenerate `requirements.txt` (command in `requirements.in`).
