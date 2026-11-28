# Finland Spatial Road Risk Intelligence System (2014–2025)

A spatial, bilingual (EN / FI) road safety analytics platform built on official open crash data from Väylävirasto (Finnish Transport Infrastructure Agency). Unifies 180,734 geocoded accidents and 309,834 participant records (2014–2025) in an embedded DuckDB R-Tree spatial warehouse, exposed via a FastAPI REST service and an interactive Streamlit + Folium map dashboard.

## Data Source

- Provider: Väylävirasto (Finnish Transport Infrastructure Agency) — Aineistonvälitysalusta (AVA)
- Dataset Portal: https://aineistot.vayla.fi/spa/ava/Tie/Tieliikenneonnettomuudet/
- Coverage: 2014–2025 (including 2025 preliminary records)
- Data License: Creative Commons Attribution 4.0 International (CC BY 4.0)

## Features

- Multi-Schema Spatial Ingestion (src/ingestion/ingest_all.py): Harmonizes legacy (2014–2021) and modern (2022–2025) Väylävirasto schemas across UTF-8, ISO-8859-1, and UTF-16 LE encodings, projecting ETRS-TM35FIN (EPSG:3067) metric geometries alongside WGS84 (EPSG:4326) coordinates with an R-Tree spatial index.
- Deterministic Spatial Risk Engine (src/scoring/risk_engine.py): Evaluates radial buffers using severity weights, 5-year half-life exponential temporal decay, linear distance attenuation, and area-normalized 0–100 risk calibration.
- Bilingual Taxonomy Layer (src/i18n/translator.py): Preserves canonical Finnish keys in DuckDB while translating severities, road surfaces, lighting, participant types, and all 80+ Väylävirasto collision mechanisms into English.
- FastAPI Backend (src/api/main.py): Provides /health, /api/v1/risk/point, and /api/v1/risk/route endpoints.
- Interactive Map Explorer (src/ui/app.py): Supports cascading Finnish Region (Maakunta) and Municipality (Kunta) filtering, top-10 250m grid hotspot auto-jump, winter/road-user filters, and click-anywhere map evaluation.

## Quick Start

Requires [uv](https://docs.astral.sh/uv/) (`brew install uv`).

1. Install the exact locked dependencies (creates `.venv/`):
   `uv sync`

2. Rebuild the DuckDB spatial warehouse (optional — pre-built `data/processed/road_risk.duckdb` is included):
   Download the 2014–2025 CSV datasets from https://aineistot.vayla.fi/spa/ava/Tie/Tieliikenneonnettomuudet/, place them in `data/raw/`, and run:
   `uv run python src/ingestion/ingest_all.py`

3. Start the FastAPI backend:
   `uv run uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload`

4. Start the Streamlit map explorer (in a second terminal):
   `PYTHONPATH=. uv run streamlit run src/ui/app.py`

5. Run the checks (same as CI):
   `uv run ruff check . && uv run pytest`

## Hosting

- **Dashboard:** Streamlit Community Cloud, main file `streamlit_app.py`, Python 3.12. It fetches the pinned database on first start. Render (`render.yaml`) also works.
- **API:** Vercel, root directory `deploy/vercel` (see its README), or Render.

## Architecture

One job per module (`core`, `ingestion`, `scoring`, `i18n`, `api`, `ui`). See [docs/architecture.md](docs/architecture.md).

## Documentation & Contributing

- [docs/](docs/README.md): roadmap, current project status, architecture decision records (ADRs) and the development log.
- [CONTRIBUTING.md](CONTRIBUTING.md): development workflow (GitHub Flow, Conventional Commits, Definition of Done).
- [CLAUDE.md](CLAUDE.md): project rules for AI coding agents.

## License

- Source Code: Licensed under CC BY-NC 4.0 (Non-Commercial use only — see LICENSE).
- Underlying Dataset: Väylävirasto open data licensed under CC BY 4.0.
