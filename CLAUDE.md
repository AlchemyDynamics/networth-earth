# NetWorth Earth

## Project Overview
NetWorth Earth is a 3D geospatial wealth density visualization built as a single-file web application. It renders hexagonal columns over a dark map basemap showing the concentration and magnitude of household wealth across US localities (with global expansion planned). The goal is to let users compare localities and understand how net worth shapes communities — from billionaire enclaves to working-class metros.

## Tech Stack
- **MapLibre GL JS v4** — Open-source WebGL map renderer (BSD-3, free, no API key)
- **deck.gl v9** — 3D WebGL data visualization layers over MapLibre
- **CARTO Basemaps** — Free dark-matter and voyager tile styles (no key required)
- **Vanilla JS / HTML5 Canvas** — No build step, no npm, single `.html` file
- **Data sources:** US Census ACS 2022, IRS SOI TY2022, Zillow ZHVI 2024

## Project Structure
```
networth-earth/
├── index.html          ← Full application (MapLibre + deck.gl, inline CSS + JS)
├── CLAUDE.md           ← This file
└── networth-earth.md   ← Design document, data layer specs, roadmap
```

## Data Architecture
Wealth data is embedded directly in `index.html` as a JS array. Each entry represents a US county or metro area with:
- `name` — County/metro label
- `lat`, `lng` — Centroid coordinates
- `population` — 2022 estimate
- `medianIncome` — ACS 2022 median household income
- `highEarnerPct` — % of households with income $200k+ (IRS SOI proxy)
- `medianHomeValue` — Zillow ZHVI 2024 approximation
- `wealthScore` — Composite score (0–100): 35% income + 40% earner density + 25% home value

## Visualization Architecture
- **Layer:** `deck.gl ColumnLayer` with `diskResolution: 6` (hexagonal prisms)
- **Height:** Proportional to selected wealth metric × user-controlled elevation scale
- **Color:** Dark green → bright green → yellow-green → gold gradient (low → elite wealth)
- **Radius:** Scales with county population (8km min, 40km max)
- **Interactivity:** Hover tooltips, metric switcher, elevation slider

## Future Layers (Planned)
- Global UHNWI city dots (Knight Frank data)
- IRS ZIP-level $1M+ earner density
- Census tract drill-down on city zoom
- Wealth migration flow arcs
- Volumetric/sphere overlay mode
- Time-series animation (wealth change over years)

## Development Commands
No build step required. Open `index.html` directly in a browser or serve with:
```
python3 -m http.server 8080
```

## Conventions
- All application code lives in `index.html` — no separate JS/CSS files unless scope demands it
- Data arrays use compact format (array of arrays) and are processed into objects at runtime
- New data layers are added as additional `deck.gl` layer classes in `getLayers()`
- UI panels use the established dark glassmorphism style (rgba background + backdrop-filter)
- Color scales follow the green→gold gradient convention for wealth density

## Git Workflow
- Always commit and push changes to the `main` branch on the remote after every meaningful change.
- Commits must be done in manageable, logical chunks — one feature, fix, or concern per commit.
- Write descriptive commit messages explaining **what** changed and **why**. Use imperative mood ("Add global city layer", "Fix tooltip positioning").
- After every commit, run `git push origin main` to keep the remote in sync.
- Never leave uncommitted changes at the end of a session.
