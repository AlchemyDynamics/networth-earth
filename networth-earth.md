# NetWorth Earth — Design Document

## Vision
A Google Earth–style 3D visualization that makes wealth density tangible and comparable. Fly over Manhattan and see towering gold columns. Pan to rural Mississippi and see low, dark-green stubs. The goal is not to celebrate or shame — it's to make the invisible visible: how does the concentration of net worth in a locality shape what life looks like there?

## Core User Experience
1. App opens to a 3D-tilted view of the continental US, dark basemap, columns glowing green-to-gold.
2. User orbits, pans, zooms — columns maintain geographic fidelity.
3. Hovering a column shows: county name, median income, home value, high earner density, composite wealth score.
4. Switching metrics (composite / income / earner density / home value) animates column heights and colors in real time.
5. Elevation slider controls visual drama vs. geographic accuracy.

---

## Data Sources (US Phase)

### Primary: US Census ACS 5-Year Estimates (2022)
- **What:** Median household income, income distribution by bracket, per capita income
- **Granularity:** Census tract → ZIP (ZCTA) → County
- **API:** `https://api.census.gov/data/2022/acs/acs5` — free, no key for dev use
- **Current vintage:** 2020–2024 5-year estimates (released Dec 2024)
- **Usage:** Primary income metric; drives `medianIncome` field

### Secondary: IRS Statistics of Income (SOI) ZIP Code Data (TY2022)
- **What:** Count of returns by AGI bracket — enables $200k+, $500k+, $1M+ earner density
- **Granularity:** ZIP code (aggregated to county for MVP)
- **Format:** Excel downloads, no API
- **URL:** https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-zip-code-data-soi
- **Usage:** `highEarnerPct` field (% households $200k+ AGI)

### Tertiary: Zillow Home Value Index (ZHVI, 2024)
- **What:** Typical home values updated monthly at ZIP level
- **Granularity:** ZIP code, neighborhood, city, county, metro
- **Format:** Free CSV downloads at zillow.com/research/data
- **Usage:** `medianHomeValue` field — strong proxy for household wealth

### Derived: Composite Wealth Score (0–100)
```
wealthScore = (medianIncome / 160000) × 35
            + (highEarnerPct / 30)     × 40
            + (medianHomeValue / 2.5M) × 25
```
Normalized and capped at 100. Weights earner density most heavily because $200k+ income is a more selective filter for true high-net-worth presence than median income alone.

---

## Visualization Layers

### Layer 1 (MVP): US County Wealth Columns
- **Type:** `deck.gl ColumnLayer`
- **Geometry:** Hexagonal prisms (`diskResolution: 6`)
- **Position:** County/metro centroids (lat/lng)
- **Height:** Selected metric × elevation scale
- **Radius:** Scaled to population (8–40km)
- **Color:** Dark green → bright green → lime → gold (low → elite)
- **Data points:** ~120–200 major US counties/metros (embedded)

### Layer 2 (Planned): IRS ZIP $1M+ Earner Dots
- **Type:** `deck.gl ScatterplotLayer`
- **Data:** IRS SOI ZIP-level returns with AGI $1M+
- **Encoding:** Circle size = count of $1M+ returns, color = red-orange

### Layer 3 (Planned): Global UHNWI City Columns
- **Type:** `deck.gl ColumnLayer` (world zoom)
- **Data:** Knight Frank Wealth Report 2025 — UHNWI headcount by city (~100 cities)
- **Trigger:** Activates when map zoom < 3 (world view)

### Layer 4 (Planned): Census Tract Drill-Down
- **Type:** `deck.gl H3HexagonLayer`
- **Trigger:** Activates when map zoom > 9 (city zoom)
- **Data:** Census ACS API fetched dynamically for visible tract bounding box
- **Encoding:** H3 hexagons at resolution 7–8

### Layer 5 (Planned): Wealth Migration Flows
- **Type:** `deck.gl ArcLayer`
- **Data:** Henley Private Wealth Migration Report 2025 flows
- **Encoding:** Arc thickness = HNWI volume, color = inflow (green) / outflow (red)

### Layer 6 (Planned): Volumetric Sphere Overlay
- **Type:** Custom WebGL / Three.js overlay or `deck.gl ScatterplotLayer` with large radii
- **Encoding:** Translucent sphere, radius = wealth mass, color = density
- **Toggle:** On/off switch alongside column layer

---

## UI / HUD Design

### Left Panel (Controls)
- Title: "NetWorth Earth" + subtitle "US Wealth Density · 2022–2024"
- Metric selector: 4 buttons (Composite / Median Income / High Earner Density / Home Value)
- Elevation slider: 1–100 (controls column height drama)

### Right Panel (Stats)
- Total data points loaded
- National median income (weighted)
- Highest wealth county

### Bottom Right (Legend)
- Color gradient bar: Low → Medium → High → Elite
- Current metric label
- Min/max value labels

### Tooltip (Hover)
- County/metro name
- Median household income
- Median home value
- High earner density (% $200k+)
- Population
- Composite wealth score (X / 100)

---

## Tech Stack Decision Log

### Why MapLibre over Google Maps
- Google Maps now requires a billing account even for the free tier
- New subscription model: $100–$1,200/month — not viable for an indie project
- MapLibre is BSD-3 licensed: free forever, commercially usable, no API key

### Why MapLibre over Mapbox
- Mapbox GL JS v2+ is proprietary (not open source)
- MapLibre is a community-maintained fork of Mapbox GL JS v1.x
- Identical API surface, identical deck.gl interleaved mode support

### Why deck.gl for visualization
- First-class `ColumnLayer` with `diskResolution: 6` produces perfect hexagonal prisms
- Interleaved mode with MapLibre gives proper 3D occlusion (columns occlude roads, buildings)
- Transition animations built in (smooth metric switching)
- Modular: adding H3HexagonLayer, ArcLayer, ScatterplotLayer requires no architectural changes
- Powers Uber, Airbnb, and other production mapping dashboards

### Why CARTO basemap tiles
- Free, no API key, used in deck.gl's own documentation examples
- Dark Matter style optimized for data visualization overlay
- Vector tiles support MapLibre's native tilt, rotation, and WebGL2 rendering

### Why embedded data (vs. live API)
- MVP philosophy: works offline, no API rate limits, instant load
- Census ACS API returns 3,200+ county records → manageable but adds latency
- Future milestone: live Census API fetch for drill-down at city zoom level

---

## Phase Roadmap

### Phase 1 (Current): US County MVP
- [x] MapLibre + deck.gl stack established
- [x] ~120 major US county/metro data points embedded
- [x] 4 switchable metrics
- [x] Elevation slider
- [x] Hover tooltips
- [x] Composite wealth score

### Phase 2: US Density Expansion
- [ ] Fetch full Census ACS county data via API (3,200+ counties)
- [ ] Embed county FIPS → centroid lookup table
- [ ] IRS SOI ZIP $1M+ earner dot layer
- [ ] Zillow ZIP home value layer
- [ ] Basemap toggle (dark / satellite)

### Phase 3: City Drill-Down
- [ ] Census tract layer activates at zoom 9+
- [ ] Dynamic Census ACS API fetch for visible bounding box
- [ ] H3HexagonLayer at resolution 7–8
- [ ] Neighborhood-level tooltips

### Phase 4: Global Expansion
- [ ] Knight Frank city UHNWI layer (global, ~100 cities)
- [ ] UBS country-level choropleth layer
- [ ] Forbes billionaire dot layer (komed3 API)
- [ ] Global/US view toggle with smooth zoom transition

### Phase 5: Advanced Overlays
- [ ] Volumetric sphere mode
- [ ] Wealth migration arc layer
- [ ] Time-series animation (2015–2024 ACS vintages)
- [ ] Side-by-side locality comparison panel

---

## Key Data References
- IRS SOI ZIP: https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-zip-code-data-soi
- Census ACS API: https://api.census.gov/data/2022/acs/acs5
- Zillow Research: https://www.zillow.com/research/data/
- Knight Frank Wealth Report: https://www.knightfrank.com/wealthreport
- UBS Global Wealth Report: https://www.ubs.com/global/en/wealthmanagement/insights/global-wealth-report.html
- Forbes komed3 API: https://github.com/komed3/rtb-api
- Opportunity Insights: https://opportunityinsights.org/data/
- deck.gl docs: https://deck.gl/docs
- MapLibre docs: https://maplibre.org/maplibre-gl-js/docs/
