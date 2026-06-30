# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

AgriPulse — a BAH 2026 hackathon prototype for AI-driven crop type classification, moisture stress detection, and irrigation advisory from satellite data. Monorepo with a Python FastAPI backend (Google Earth Engine + scikit-learn) and a React SPA frontend (Deck.gl + MapLibre).

## Commands

### Backend (`backend/`)
```bash
# Activate the venv (already exists at backend/.venv)
.venv\Scripts\activate                 # Windows
source .venv/bin/activate              # macOS/Linux

pip install -r requirements.txt        # install/update deps
uvicorn main:app --reload              # dev server at http://localhost:8000
python -m py_compile <file>.py         # syntax-check a single file
```
There is no test suite. Syntax-check all backend files as a verification gate:
```bash
python -m py_compile main.py config.py routers/*.py services/*.py ml/*.py schemas/*.py utils/*.py
```

### Frontend (`frontend/`)
```bash
npm install
npm run dev          # Vite dev server at http://localhost:5173 (proxies /api -> :8000)
npm run build        # tsc -b && vite build — the primary verification gate (type-check + bundle)
```

Both servers must run simultaneously. The Vite dev server proxies `/api/*` to the backend (configured in `vite.config.ts`).

## Critical dependency: Google Earth Engine

**Nothing renders until GEE auth works.** There is no synthetic/demo fallback. All analysis endpoints return `503` with a clear error if GEE is not initialized.

Two auth paths (configured in `backend/.env`):
1. **Service account** — set `GEE_SERVICE_ACCOUNT_KEY` (path to JSON key) + `GEE_PROJECT`.
2. **Interactive** — run `earthengine authenticate` once, optionally set `GEE_PROJECT`.

`GET /api/health` reports `gee: ok` or `gee: unavailable` with the specific error. The frontend header badge reflects this status.

`services/gee_client.py` initializes GEE non-fatally at startup — the server boots even without credentials, surfacing auth failures through `/api/health` instead of crashing.

## Architecture

### Data flow
```
Frontend (Deck.gl) → FastAPI REST → GEE Python API → Sentinel-2/S1/MODIS/CHIRPS
```
GEE renders raster tiles server-side via `getMapId()`. The backend proxies tile URLs and returns GeoJSON/JSON for vectors, stats, and time-series. No local raster storage.

### Backend layers

**Routers** (`routers/`) — FastAPI endpoints. All GEE-dependent routers call `require_gee()` from `routers/deps.py` via `resolve_geometry()`, which raises a clear `503` if GEE is down.

**Services** (`services/`) — GEE computation logic:
- `gee_client.py` — initialization, status, `require_gee()` guard
- `sentinel2.py` — cloud-masked S2 composites + optical indices
- `sentinel1.py` — SAR VV/VH composites with speckle filtering
- `indices.py` — NDVI, EVI, NDWI, LSWI, VH/VV ratio as ee.Image transforms
- `modis_et.py` + `chirps.py` — reference ET and rainfall
- `phenology.py` — Savitzky-Golay NDVI smoothing → SOS/peak/senescence/maturity (pure Python/numpy, no GEE)
- `water_balance.py` — FAO-56 Kc × ET0, deficit-first design (pure Python, no GEE). Actual ET is an **injectable optional** parameter.
- `stress_classifier.py` — VCI computation + stage-aware stress thresholds. Stage offset is **subtracted** from VCI (positive offset = stricter).
- `explain.py` — assembles the "Why?" reasoning cascade for a clicked field
- `cache.py` — `diskcache`-based file cache wrapping expensive GEE calls
- `tile_server.py` — `ee.Image.getMapId()` → XYZ tile URL template

**ML** (`ml/`) — crop classification pipeline:
- `feature_extraction.py` — multi-temporal optical + SAR feature stack as a single ee.Image
- `training_data.py` — loads labelled GeoJSON points from `ml/ground_truth/<region>.geojson`
- `crop_classifier.py` — dual RF: scikit-learn (accuracy/Kappa/confidence) + GEE smileRandomForest (spatial map)

### Single sources of truth

- **`utils/constants.py`** — crop classes (4: rice/wheat/cotton/others), FAO-56 Kc tables, VCI stress thresholds, stage offsets, advisory bins, preset regions (Bhakra/Mahi/Tungabhadra), season date windows. Adding a crop or region means updating this file.
- **`utils/color_maps.py`** — palettes derived from `constants.py`, used for both GEE tile rendering and frontend legends.
- **`ml/ground_truth/bhakra.geojson`** — training labels (48 seed/template points; replace with real ground truth for >85% accuracy).

### Frontend layers

- **`state/AppContext.tsx`** — React context holding regionId, season, crop, stage, and backend health. No Redux.
- **`api/endpoints.ts`** — typed wrappers for all backend REST calls.
- **`views/MapWorkspace.tsx`** — shared map container used by crop/stress/irrigation views. Manages layer loading, click → explainability panel.
- **`components/map/DeckGLMap.tsx`** — Deck.gl `MapboxOverlay` on a MapLibre + OSM basemap. Confidence-based opacity for crop layer.
- **`components/shared/ExplainPanel.tsx`** — the "Why?" cascade UI.
- **`@/` path alias** maps to `frontend/src/` (configured in both `tsconfig.json` and `vite.config.ts`).

## Conventions

- Backend uses `from __future__ import annotations` everywhere for forward-reference support.
- Frontend uses `@/` imports, Tailwind only (custom `leaf`/`soil` color scales in `tailwind.config.ts`), and `lucide-react` for icons.
- Cached functions in routers must take only JSON-serializable args (tuples, not ee.Geometry). See `_classify()` in `routers/classification.py` for the pattern: the outer endpoint calls `resolve_geometry()`, converts bbox to `tuple`, and passes that to the `@cached` inner function.
- GEE tile URLs from `tile_server.py` are consumed directly by the frontend as raster overlays — the backend never downloads raster data.
- Water balance is **deficit-first**: baseline depends only on ETc and CHIRPS rainfall. MODIS actual-ET is an optional refinement that never blocks the pipeline.

## Key constraints

- **Random Forest only** — no XGBoost. RF is simpler, stable, interpretable, exposes `predict_proba` natively, and matches ISRO literature.
- **4 crop classes only** (rice/wheat/cotton/others) — fewer well-separated classes for higher accuracy.
- **No Mapbox token** — the frontend uses MapLibre GL + free OpenStreetMap raster tiles.
- **Crop class integer codes must stay stable** — they align with saved `.joblib` model files in `ml/models/`.
