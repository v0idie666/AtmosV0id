# AtmosV0id v0.5.1 — Development preview

## Run
Open index.html via a local HTTP server (for example, python -m http.server 8080) or deploy via GitHub Pages. Internet access is required for the MapLibre CDN, OpenFreeMap tiles and Open-Meteo API. No credentials or build step are required.

## Implemented
- MapLibre interactive map, initially centred on Johannesburg.
- 35 viewport-dependent sample coordinates, retrieved from Open-Meteo in a batched request. A padded region is reused while it covers the viewport and is not too coarse for the zoom level. Map movement outside coverage temporarily hides model layers rather than extrapolating unbounded data.
- Independent interpolated model cloud cover and precipitation-rate fields, with temperature labels rendered on the canvas. Fields remain coarse, bounded by the current viewport sample grid; the visual smoothness is not higher meteorological resolution. Current precipitation is converted from its interval total to mm/h, while forecast frames use hourly totals.
- Canvas wind pathlines using midpoint integration through inverse-distance weighted model winds. Particles retain up to 24 geographic positions and fade toward their tails, with staggered lifetimes and adjustable speed/density. Motion is visually accelerated, not a real-time air parcel trajectory. Browser animation smoothness and CPU usage still need testing.
- Click-to-inspect model conditions, manual refresh and a 15-minute refresh interval for visible tabs. Viewport requests are debounced and limited to at most one every 30 seconds, with a local 120-grid-request daily cap and five-minute backoff after a 429. This is a development safeguard, not a guarantee of provider quota compliance.
- Model valid time and errors displayed; previous grid data retained if a refresh fails.
- OpenFreeMap Liberty geographic basemap; attribution provided through MapLibre.
- Current model plus up to 24 upcoming hourly forecast frames, scrubbing and playback; point inspection remains current-model only.

- Submit-based location search via Open-Meteo Geocoding (GeoNames); quieter map labels and local browser-time forecast display. The selected point is refreshed with the grid. Browser validation pending.

- Model precipitation uses local bilinear interpolation across grid cells, a revised 0.1–50+ mm/h palette and minimum-intensity control; missing cell corners are left transparent.
- Experimental RainViewer observed radar: independent timestamp selection, latest-frame refresh every five minutes while visible and following the latest frame, opacity and optional coverage mask. Maximum source zoom 7, provider palette 2; historical frames only. Attribution links included. Personal/educational development use; verify terms before wider rollout.

- Weather basemap is now the default: custom geographic colours, subdued land cover, simplified place labels, administrative boundaries, and hidden roads/buildings. Optional hillshading uses Mapzen/AWS Terrarium elevation tiles. Street mode restores the previous basemap properties without reloading weather sources. Terrain tile access and appearance require browser validation.

## Known limits
- This is a development preview, not a verified production release. Browser and endpoint testing still required.
- OpenFreeMap public tiles have no SLA; verify rendering and attribution in the browser.
- Weather conditions are numerical model data, not observed radar, satellite imagery or lightning strikes. Grid sampling is coarse and changes with viewport size, not native model resolution. The map is bounded to avoid antimeridian and polar issues; full global tile-based weather coverage remains future work.
- Open-Meteo free API is for non-commercial use; review request accounting, public deployment and terms before scaling.
- Optional experimental EUMETSAT MTG FCI infrared WMS overlay, off by default. Provider default image timestamp, browser CORS, coverage, rendering and applicable product usage conditions still require validation. Satellite is independent of the model forecast timeline; no observation playback yet.
- No live lightning, severe-weather alerts, satellite historical playback or 3D globe yet. Radar history selection is implemented, not automatic radar animation. RainViewer lists South African stations but live API availability and coverage for Gauteng have not been verified. Frame timestamps are composite generation times, not necessarily individual station observation times. Missing coverage and no precipitation are not equivalent.
- Viewport-seeded canvas wind trails, temperature labels, bottom forecast timeline, precipitation legend and full-screen control; browser performance testing pending.
- GitHub Pages must be enabled by the repository owner. Keep main unchanged until review and browser testing are complete.

## Next
Validate browser operation and South African data access. Add a provider abstraction, separately timestamped observed feeds and coverage masks; then evaluate GPU-based wind rendering and forecast point inspection.

Sources: https://open-meteo.com/en/docs and https://maplibre.org/maplibre-gl-js/docs/ and https://openfreemap.org/ and https://view.eumetsat.int/productviewer/productDetails/mtg_fd%3Air105_hrfi?v=default

Radar docs: https://www.rainviewer.com/api/weather-maps-api.html and https://www.rainviewer.com/api/transition-faq.html

Terrain attribution: https://github.com/tilezen/joerd/blob/master/docs/attribution.md
