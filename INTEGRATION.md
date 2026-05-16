# RF LOS Visualizer — How It Works & Integration Guide

## Overview

This document covers two things:

1. **How the current demo works** — every component, every formula, every assumption
2. **What changes when integrating with a real system** — deck.gl, real Overture buildings, live cell site data from DuckDB/pmtiles

---

## Part 1 — How the Demo Works

### Data Flow

```
generateBuildings()           (once on page load)
        │
        ▼
~180 procedural GeoJSON features
with height, bldEast, bldNorth
        │
        │   on load / antenna change / slider move
        ▼
computeCoverage(geojson)
  ├── Gate 1: range filter
  ├── Gate 2: horizontal beam gate
  ├── Gate 3: vertical beam gate
  └── Gate 4: LOS shadow + Fresnel
        │
        ▼
Each feature gets:
  coverage    = 'covered' | 'partial' | 'shadowed' | 'out-of-beam'
  rssi        = dBm value (or -999 if out-of-beam)
  illumPct    = 0–100% of building height illuminated
  fresnelLoss = dB loss from Fresnel zone obstruction
        │
        ▼
map.getSource('buildings').setData(geojson)
        │
        ▼
MapLibre fill-extrusion layer
  color driven by 'coverage' and 'rssi' via step expression
  opacity driven by 'coverage'
```

---

### Coordinate System

All geometry is computed in a flat local East/North coordinate system centred on a fixed reference point (`CENTER = { lon, lat }`).

```js
// lon/lat → local metres (East, North)
toLocal(lon, lat)
  dx = (lon - CENTER.lon) × 111320 × cos(CENTER.lat)   // East metres
  dy = (lat - CENTER.lat) × 111320                      // North metres

// local metres → lon/lat
fromLocal(e, n)
```

This approximation is accurate to <0.1% within ±20 km of the reference point. For a production system, the reference point must move with the antenna (see Part 2).

---

### Building Data (Demo Only)

Buildings are procedurally generated in `generateBuildings()`:

- **Grid**: 10 columns × 12 rows of city blocks
- **Block size**: 88 m (E) × 58 m (N), streets 22 m wide
- **1–3 buildings per block**, split E-W or N-S with random proportions
- **Height distribution**: 7–25 m (38%), 22–70 m (27%), 60–140 m (20%), 110–310 m (15%)
- **Height is centre-weighted**: buildings near grid centre are biased taller
- **PRNG**: Mulberry32 with fixed seed → same layout every reload

Each feature carries:

| Property | Description |
|---|---|
| `height` | Building height in metres |
| `minHeight` | Always 0 (no podiums in demo) |
| `bldEast` | Footprint extent in East direction (metres) |
| `bldNorth` | Footprint extent in North direction (metres) |
| `coverage` | Computed: `covered` / `partial` / `shadowed` / `out-of-beam` |
| `rssi` | Computed: received signal strength (dBm), or −999 |
| `illumPct` | Computed: % of building height above the shadow line |
| `fresnelLoss` | Computed: Fresnel zone diffraction loss (dB) |

---

### Antenna Parameters

```js
const antenna = {
  lon, lat,          // position (WGS84)
  height,            // m AGL — height of antenna phase centre above ground
  azimuth,           // ° compass — direction antenna faces (0=N, 90=E)
  tilt,              // ° downtilt — positive = beam pointing below horizontal
  hbw,               // ° — horizontal 3 dB beamwidth
  vbw,               // ° — vertical 3 dB beamwidth
  maxRange,          // m — maximum computation radius
  freq_GHz,          // carrier frequency
  txPower_dBm,       // transmit power at antenna port
  gain_dBi,          // antenna boresight gain
}
```

---

### The Coverage Algorithm (`computeCoverage`)

All buildings are pre-sorted by distance from the antenna (ascending). This is required for the LOS shadow pass to work correctly — when checking whether building B is blocked, we only need to check buildings with index j < i, which are guaranteed to be closer.

#### Gate 1 — Range

```
if dist > maxRange OR dist < 1m  →  out-of-beam
```

#### Gate 2 — Horizontal Beam

```
azDiff = angleDiff(bearing_to_building, antenna_azimuth)   // signed, −180..+180°

if |azDiff| > HBW/2  →  out-of-beam
```

`angleDiff` wraps correctly through 0°/360°.

#### Gate 3 — Vertical Beam (range-overlap test)

The beam illuminates a height interval at the target's distance:

```
beamCentreElev = −tilt                           // negative = looking down
beamTopH = antenna_height + dist × tan(beamCentreElev + VBW/2)
beamBotH = antenna_height + dist × tan(beamCentreElev − VBW/2)

if beamTopH < 0 OR beamBotH > building_height  →  out-of-beam
```

The test is: does [beamBotH, beamTopH] overlap [0, building_height]?
This is the correct range-overlap check. A previous incorrect version used the midpoint elevation ± a stacked tolerance which broke for tall nearby buildings.

#### Gate 4 — LOS Shadow + Fresnel

For each closer building (blocker O, height `oh`, distance `od`):

**Step 1 — Angular alignment check**

The lateral offset of blocker O's centroid from the ray to the target is:
```
perpOff = od × sin(angleDiff(blocker_bearing, target_bearing))
```

The blocker's projected cross-section perpendicular to the ray direction β:
```
crossSection = bldEast × |cos β| + bldNorth × |sin β|
```

This is the formula for the shadow width of an axis-aligned rectangle (E extent `bldEast`, N extent `bldNorth`) viewed along direction β. It handles the case correctly when a building is oriented obliquely to the ray.

```
if perpOff > crossSection/2 + 1.5m  →  skip this blocker
```

The 1.5 m tolerance accounts for centroid-vs-edge approximation in the footprint.

**Step 2 — Shadow height extrapolation**

The ray from the antenna through the top of blocker O, extrapolated to the target's distance:

```
shadowH = antenna_height + (oh − antenna_height) × (dist / od)
```

This is the height of the shadow line on the target building's plane. Physical interpretation:
- `shadowH ≤ 0` — blocker is too short relative to antenna; casts no upward shadow on target
- `0 < shadowH < h` — lower `shadowH` metres of building are in shadow; upper portion is illuminated
- `shadowH ≥ h` — entire building is fully shadowed

The algorithm tracks `maxShadowH` (the highest shadow line from any blocker) across all angularly-aligned closer buildings.

**Step 3 — Fresnel zone correction**

For the same blocker, the first Fresnel zone radius at its location is:

```
r₁ = √( λ × d₁ × d₂ / (d₁ + d₂) )

where:
  λ  = carrier wavelength (m) = 0.3 / freq_GHz
  d₁ = distance from antenna to blocker
  d₂ = distance from blocker to target building
```

The clearance is measured from the blocker's roof to the LOS line (antenna → building top):

```
clearance = (antenna_height + (h − antenna_height) × d₁/dist) − oh
```

Diffraction loss:
```
if clearance ≥ 0 AND clearance < r₁:
    L = 6 × (1 − clearance/r₁)          // partial Fresnel zone: 0–6 dB
if clearance < 0:
    v = |clearance| / r₁
    L = 6 + 9v + 1.27v²                  // Fresnel–Kirchhoff knife-edge approximation
```

This correctly models the ~6 dB loss when the LOS is just grazing the obstacle, increasing to higher values when the obstacle penetrates into the Fresnel zone.

**Step 4 — Illumination fraction and coverage state**

```
illuminatedFrac =
    maxShadowH < 0  →  1.0    (no shadow at all)
    maxShadowH ≥ h  →  0.0    (fully blocked)
    else            →  (h − maxShadowH) / h

coverage =
    illuminatedFrac ≤ 0.05  →  'shadowed'   (fully or nearly fully blocked)
    illuminatedFrac < 0.90  →  'partial'    (partially illuminated)
    else                    →  'covered'    (≥90% of height illuminated)

shadowLoss =
    'shadowed'  →  30 dB + fresnelLoss
    'partial'   →  fresnelLoss + (1 − illuminatedFrac) × 18 dB
    'covered'   →  fresnelLoss only
```

#### RSSI Calculation

```
FSPL (dB) = 20 × log₁₀(distance_m) + 20 × log₁₀(freq_Hz) − 147.55

hGain (dB) = −min(3 × (2 × |azDiff| / HBW)², 30)      // ITU-R M.2101
vGain (dB) = −min(3 × (2 × |elevDiff| / VBW)², 30)     // same pattern, vertical axis

RSSI (dBm) = TxPower + AntennaGain − FSPL − ClutterLoss − shadowLoss + hGain + vGain
```

`ClutterLoss = 15 dB` is a fixed urban LoS clutter allowance. The ITU-R M.2101 gain pattern gives −3 dB at the half-power beamwidth edge, rolling off to −30 dB (front-to-back ratio floor) beyond the beam.

The vertical gain uses the elevation angle to the **centre of the illuminated portion** of the building, not the building midpoint — this matters when the shadow line cuts through the building.

---

### Rendering

The MapLibre `fill-extrusion` layer uses a `step` expression on `rssi`:

| RSSI | Colour | Meaning |
|---|---|---|
| ≥ −55 dBm | `#00ff88` bright green | Strong signal |
| −55 to −65 | `#88ff00` lime | Good |
| −65 to −75 | `#ffee00` yellow | Fair |
| −75 to −85 | `#ff8800` orange | Weak |
| < −85 dBm | `#ff3300` red | Very weak |
| shadowed | `#6600aa` purple | Geometrically blocked |
| out-of-beam | `#1e3a5f` dark blue | Outside antenna sector |

Opacity: out-of-beam 0.65, shadowed 0.85, all others 0.92.

---

### Known Limitations of the Demo

| Limitation | Impact | Notes |
|---|---|---|
| Centroid-based geometry | LOS accuracy ±building-width | Full polygon ray intersection would be more accurate but ~10× slower |
| Flat terrain (ground = 0 m everywhere) | Significant error on hilly sites | Real terrain DEM needed for accurate results |
| Buildings treated as solid rectangular prisms | Over-blocks some rays | Overture buildings are actual polygon shapes; demo uses bounding-box approximation |
| `bldEast`/`bldNorth` assume grid alignment | Wrong cross-section for rotated buildings | Real buildings can have any orientation; need polygon-ray intersection |
| Single clutter loss constant (15 dB) | No spatial variation in clutter | ITU-R P.1411 or local clutter models would improve this |
| No earth curvature | Error > ~7 km | Adds ~`d²/17000` metres of effective obstacle height |
| No atmospheric refraction | Small error at low elevation angles | k-factor correction needed for long links |
| O(n²) algorithm | Too slow for >1000 buildings | Needs spatial indexing for production |

---

## Part 2 — Integration with the Real System

### Architecture Change Summary

| Component | Demo | Real System |
|---|---|---|
| Buildings | Procedural GeoJSON (~180 features) | Overture via DuckDB + pmtiles (~46 000 features) |
| Rendering | MapLibre GL JS fill-extrusion | deck.gl GeoJsonLayer / PolygonLayer |
| Antenna input | Manual sliders | Click on cell site point with stored attributes |
| Coordinate reference | Fixed SF centre point | Dynamic — follows antenna position |
| Building query | All buildings in memory | Spatial query to DuckDB or pmtiles |
| Computation thread | Main thread | Web Worker (required at this scale) |

---

### Step 1 — Make the Coordinate System Dynamic

The current `toLocal`/`fromLocal` functions use a hardcoded `CENTER`. Replace with functions that take the reference point as a parameter:

```js
// Pass antLon/antLat as the local coordinate origin
function toLocalDyn(lon, lat, refLon, refLat) {
  const cosLat = Math.cos(refLat * Math.PI / 180);
  return [
    (lon - refLon) * 111320 * cosLat,
    (lat - refLat) * 111320
  ];
}
```

All distance and bearing functions should call this version. This lets you place the antenna anywhere in the world without accumulated floating-point error from a fixed reference.

---

### Step 2 — Replace Building Generation with a Real Data Query

The `generateBuildings()` call needs to become a query. Three approaches ranked by accuracy:

#### Option A — DuckDB HTTP endpoint (recommended)

Add a route to your existing backend that returns buildings in a spatial radius as GeoJSON:

```sql
-- buildings_in_radius.sql
SELECT
    id,
    ST_AsGeoJSON(geometry)::json  AS geometry,
    height,
    -- Derive bldEast / bldNorth from the bounding box as a first approximation.
    -- For full accuracy, compute actual polygon extents projected onto the ray.
    ST_XMax(geometry) - ST_XMin(geometry)  AS bbox_east_m,   -- degrees; convert to metres
    ST_YMax(geometry) - ST_YMin(geometry)  AS bbox_north_m
FROM buildings
WHERE
    height IS NOT NULL
    AND height > 0
    AND ST_DWithin(
            geometry::geography,
            ST_Point($lon, $lat)::geography,
            $radius_m
        )
```

Return as a GeoJSON FeatureCollection. The `computeCoverage` function consumes this directly once you rename `bbox_east_m`/`bbox_north_m` to `bldEast`/`bldNorth` (with a degree-to-metre conversion at the query latitude).

The sector pre-filter can also go in SQL to reduce data transfer:

```sql
AND ST_DWithin(...)
-- Approximate azimuth sector filter using bearing
AND (
    degrees(ST_Azimuth(
        ST_Point($lon, $lat)::geography,
        ST_Centroid(geometry)::geography
    )) BETWEEN $azimuth - $hbw_half AND $azimuth + $hbw_half
    -- Handle 0/360 wrap with a second OR clause if needed
)
```

#### Option B — pmtiles client-side decode

Use the `pmtiles` JS library to request tiles covering the antenna's bounding box, decode the building features, and pass them directly to the algorithm. Works offline. More complex to set up — you need to know which tiles cover the radius at the relevant zoom levels.

#### Option C — deck.gl layer picking

```js
const pickedBuildings = deckInstance.pickObjects({
  x: screenX, y: screenY,
  radius: pixelRadius,   // depends on zoom level
  layerIds: ['buildings-layer']
});
```

Only returns features in the current viewport and at the rendered tile zoom level. Adequate for a quick prototype but misses buildings outside the screen or at different zoom levels.

---

### Step 3 — Adapt the Algorithm for Real Building Shapes

Real Overture buildings are not axis-aligned rectangles. Two properties must change:

**`bldEast` / `bldNorth`** are used as the E and N footprint extents for the cross-section formula. For a real polygon at arbitrary orientation, compute them as the axis-aligned bounding box of the polygon:

```js
function buildingExtents(ring) {
  let minE = Infinity, maxE = -Infinity, minN = Infinity, maxN = -Infinity;
  for (const [lon, lat] of ring) {
    const [e, n] = toLocalDyn(lon, lat, refLon, refLat);
    if (e < minE) minE = e;  if (e > maxE) maxE = e;
    if (n < minN) minN = n;  if (n > maxN) maxN = n;
  }
  return { bldEast: maxE - minE, bldNorth: maxN - minN };
}
```

This overestimates the cross-section for diagonal buildings (conservative — fewer false clears). For exact intersection you would need a proper ray-polygon test, which is slower.

**`base_height`** — Overture buildings sometimes have a non-zero base (podiums, underground). Use `height - min_height` as the effective height range. The LOS algorithm currently assumes ground = 0; if `min_height > 0`, adjust the shadow intersection accordingly.

---

### Step 4 — Wire Cell Site Attributes to the Antenna Object

When the user clicks a cell site point feature in deck.gl, the `onClick` handler receives the feature's properties. Map them to the `antenna` object:

```js
deckLayer.onClick = ({ object }) => {
  if (!object) return;
  const p = object.properties;

  antenna.lon         = object.geometry.coordinates[0];
  antenna.lat         = object.geometry.coordinates[1];
  antenna.height      = p.antenna_height_m  ?? p.height_agl ?? 30;
  antenna.azimuth     = p.azimuth           ?? p.bearing    ?? 0;
  antenna.tilt        = p.electrical_tilt   ?? p.downtilt   ?? 5;
  antenna.hbw         = p.h_beamwidth       ?? p.hbw        ?? 65;
  antenna.vbw         = p.v_beamwidth       ?? p.vbw        ?? 8;
  antenna.txPower_dBm = p.tx_power_dbm      ?? 43;
  antenna.gain_dBi    = p.antenna_gain_dbi  ?? 17;
  antenna.freq_GHz    = p.freq_ghz          ?? p.band_ghz   ?? 3.5;
  antenna.maxRange    = p.coverage_radius_m ?? 800;

  fetchAndCompute();   // query DuckDB + run algorithm
};
```

The exact property names depend on your cell site schema. Add fallback defaults for any missing attributes so the visualisation still runs if data is incomplete.

---

### Step 5 — Move Computation to a Web Worker

At real scale (200–2000 buildings after spatial filter), the O(n²) algorithm takes 20–200 ms. That blocks the main thread and freezes the deck.gl render loop. Move the computation to a Worker:

```js
// rf-worker.js  (separate file, no DOM access)
self.onmessage = ({ data }) => {
  const { buildings, antenna } = data;
  computeCoverage(buildings, antenna);   // same function, no changes needed
  self.postMessage({ buildings });
};

// main thread
const worker = new Worker('./rf-worker.js');

function fetchAndCompute() {
  fetchBuildings(antenna).then(buildings => {
    worker.postMessage({ buildings, antenna });
  });
}

worker.onmessage = ({ data }) => {
  updateDeckLayer(data.buildings);
};
```

All pure math functions (`toLocal`, `distanceM`, `bearingDeg`, `angleDiff`, `centroid`, `computeCoverage`) can be copied into the worker file unchanged — none of them touch the DOM.

---

### Step 6 — Replace MapLibre Rendering with deck.gl

The current rendering uses MapLibre's `fill-extrusion` layer. Replace with a deck.gl `GeoJsonLayer`:

```js
function buildingColor(properties) {
  const { coverage, rssi } = properties;
  if (coverage === 'out-of-beam') return [30,  58,  95,  165];  // dark blue
  if (coverage === 'shadowed')    return [102,  0, 170,  217];  // purple
  if (rssi >= -55)                return [0,   255, 136, 235];  // bright green
  if (rssi >= -65)                return [136, 255,   0, 235];  // lime
  if (rssi >= -75)                return [255, 238,   0, 235];  // yellow
  if (rssi >= -85)                return [255, 136,   0, 235];  // orange
  return                                 [255,  51,   0, 235];  // red
}

const coverageLayer = new GeoJsonLayer({
  id: 'rf-coverage',
  data: currentCoverageGeoJSON,       // updated after each compute
  extruded: true,
  getElevation: f => f.properties.height,
  getFillColor: f => buildingColor(f.properties),
  getLineColor: [0, 0, 0, 0],        // no outlines
  pickable: true,
  onHover: ({ object }) => setTooltip(object),
  // Critical: tells deck.gl to re-evaluate getFillColor when this changes
  updateTriggers: {
    getFillColor: [coverageVersion]   // increment coverageVersion after each compute
  }
});
```

If you want to keep your existing Overture building layer for un-covered areas (preserving texture, windows, etc.), run two layers — your existing buildings layer underneath, and the `rf-coverage` layer on top with coverage-only features filtered to covered/partial/shadowed only.

---

### Step 7 — Beam Sector Overlay in deck.gl

The beam sector polygon (currently a MapLibre `fill` layer) becomes a deck.gl `PolygonLayer`:

```js
function buildSectorPolygon(antenna) {
  const { lon, lat, azimuth, hbw, maxRange } = antenna;
  const ring = [[lon, lat]];
  for (let i = 0; i <= 48; i++) {
    const ang = (azimuth - hbw/2 + hbw * i/48) * Math.PI / 180;
    // convert local metres offset to lon/lat
    const [eLon, eLat] = fromLocalDyn(
      maxRange * Math.sin(ang),
      maxRange * Math.cos(ang),
      lon, lat
    );
    ring.push([eLon, eLat]);
  }
  ring.push([lon, lat]);
  return ring;
}

const sectorLayer = new PolygonLayer({
  id: 'beam-sector',
  data: [{ polygon: buildSectorPolygon(antenna) }],
  getPolygon: d => d.polygon,
  getFillColor: [0, 136, 255, 18],
  getLineColor: [0, 136, 255, 90],
  lineWidthMinPixels: 1,
  filled: true,
  stroked: true,
});
```

---

### Performance Budget

| Stage | Expected time | Notes |
|---|---|---|
| DuckDB spatial query | 50–200 ms | Network + query; cacheable by antenna position |
| Spatial pre-filter result size | 200–1000 buildings | After radius + sector SQL filter |
| `computeCoverage` in Worker | 10–150 ms | Scales as O(n²) on result size |
| deck.gl layer update | < 16 ms | GPU re-render, very fast |
| **Total perceived latency** | **~100–400 ms** | Acceptable for click-to-paint; too slow for drag |

For drag-to-paint (real-time as user drags the antenna): use a coarser resolution during drag (subsample buildings by 50%, skip Fresnel calculation) and run the full computation on `pointerup`. This is the same strategy used by the original MapLibre Viewshed app referenced in the initial brief.

---

### Data Requirements from Cell Site Schema

The algorithm needs these fields from each cell site record. Column names will vary — map them in the `onClick` handler.

| Needed | Typical column names | Unit | Notes |
|---|---|---|---|
| Antenna position | `lat`, `lon` | WGS84 | Point geometry |
| Antenna height | `height_agl`, `antenna_height_m` | metres AGL | Height of phase centre |
| Azimuth | `azimuth`, `bearing`, `direction` | ° compass | 0=North, clockwise |
| Electrical downtilt | `etilt`, `electrical_tilt`, `tilt` | ° | Positive = pointing down |
| Horizontal BW | `hbw`, `h_beamwidth` | ° | 3 dB beamwidth |
| Vertical BW | `vbw`, `v_beamwidth` | ° | 3 dB beamwidth |
| TX power | `tx_power`, `eirp_dbm` | dBm | At antenna port |
| Antenna gain | `gain_dbi`, `antenna_gain` | dBi | Boresight gain |
| Frequency | `freq_ghz`, `band`, `earfcn` | GHz | Or derive from EARFCN/NR-ARFCN |

If mechanical tilt is stored separately from electrical tilt, sum them: `effective_tilt = electrical_tilt + mechanical_tilt`.

If only EIRP is available (not separate TX power + gain), set `txPower_dBm = EIRP` and `gain_dBi = 0` to avoid double-counting.

---

### What Does Not Need to Change

The following components from the demo are production-ready and transfer directly:

- `computeCoverage` function — the entire algorithm
- `angleDiff`, `distanceM`, `bearingDeg`, `centroid` — coordinate utilities
- `buildBeamSector` — sector polygon geometry (update to use dynamic reference point)
- RSSI formula and constants
- Fresnel zone calculation
- ITU-R M.2101 gain pattern
- The colour scheme and RSSI band thresholds
- The tooltip data model (`coverage`, `rssi`, `illumPct`, `fresnelLoss`)

---

### What Still Needs Physics Work (Post-Integration)

These are known limitations that remain even after connecting to real data:

| Item | Current | Improvement |
|---|---|---|
| Terrain | Flat ground assumed | Sample DEM elevation at building bases and antenna site |
| Building opacity | Treated as solid walls | Add penetration loss per wall (e.g., 10–25 dB for concrete, 3–8 dB for glass) |
| Clutter loss | Fixed 15 dB everywhere | ITU-R P.1411 urban/suburban/rural model based on land use |
| Multiple sectors | One antenna at a time | Run algorithm per sector, take best RSSI per building |
| Multipath | Not modelled | Would require ray-tracing; out of scope for a LOS visualiser |
| Earth curvature | Ignored | Add `d²/(2 × 8500)` m effective height correction per blocker |
