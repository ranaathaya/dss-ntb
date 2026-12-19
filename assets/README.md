# DSSweb NTB — Public site

Static public-facing site. This package intentionally excludes the private dashboard JavaScript, authentication flows, backend configuration, household-level data, and individual coordinates.

## Publish
1. Upload the contents of this folder to the root of `ranaathaya/dss-ntb`.
2. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
3. Wait for the Pages deployment.

## Public data safety
Only publish reviewed aggregate JSON in `data/`. Never put NIK, names, KK identifiers, individual household points, raw survey files, database dumps, `.env`, API keys, or private backend code here. GeoJSON layers included here are reduced to display-only properties.

`data/statistik*.json` and `data/analisis_gedsi.json` are deliberately placeholders until aggregate values are reviewed and published. The map layers are static and do not need the laptop or FastAPI to be online.
