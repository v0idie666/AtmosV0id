# AtmosV0id v0.6.3 — Development preview

## Run
Open index.html via a local HTTP server (for example, python -m http.server 8080) or deploy via GitHub Pages. Internet access is required for the MapLibre CDN, OpenFreeMap tiles and Open-Meteo API. No credentials or build step are required.

## Implemented
- MapLibre interactive map, initially centred on Johannesburg.
- 35 viewport-dependent sample coordinates, retrieved from Open-Meteo in a batched request. A padded region is reused while it covers the viewport and is not too coarse for the zoom level. Map movement retains the previous grid within overlapping geographic coverage, while requesting a new grid as needed. Layers are hidden only where no grid overlaps; no unbounded extrapolation.
- Independent interpolated model cloud cover and precipitation-rate fields, with temperature labels rendered on the canvas. Fields remain coarse, bounded by the current viewport sample grid; the visual smoothness is not higher meteorological resolution. Current precipitation is converted from its interval total to mm/h, while forecast frames use hourly totals.
- Canvas wind pathlines using midpoint integration through inverse-distance weighted model winds. Particles retain up to 24 geographic positions and fade toward their tails, with staggered lifetimes and adjustable speed/density. Motion is visually accelerated, not a real-time air parcel trajectory. Browser animation smoothness and CPU usage still need testing.
- Click-to-inspect model conditions, manual refresh and a 15-minute refresh interval for visible tabs. Viewport requests are debounced and limited to at most one every 15 seconds, with a local 120-grid-request daily cap and five-minute backoff after a 429. This is a development safeguard, not a guarantee of provider quota compliance.
- Model valid time and errors displayed; previous grid data retained if a refresh fails.
- OpenFreeMap Liberty geographic basemap; attribution provided through MapLibre.
- Current model plus up to 24 upcoming hourly forecast frames, scrubbing and playback; point inspection remains current-model only.

- Submit-based location search via Open-Meteo Geocoding (GeoNames); quieter map labels and local browser-time forecast display. The selected point is refreshed with the grid. Browser validation pending.

- Model precipitation uses local bilinear interpolation across grid cells, a revised 0.1–50+ mm/h palette and minimum-intensity control; missing cell corners are left transparent.
- Experimental RainViewer observed radar: independent timestamp selection, latest-frame refresh every five minutes while visible and following the latest frame, opacity and optional coverage mask. Maximum source zoom 7, provider palette 2; historical frames only. Attribution links included. Personal/educational development use; verify terms before wider rollout.

- Weather basemap is now the default: custom geographic colours, subdued land cover, simplified place labels, administrative boundaries, and hidden roads/buildings. Optional hillshading uses Mapzen/AWS Terrarium elevation tiles. Street mode restores the previous basemap properties without reloading weather sources. Terrain tile access and appearance require browser validation.

- Model thunderstorm markers use WMO weather codes 95, 96 and 99, and follow the forecast timeline; no inferred strike locations. Optional CAPE (J/kg) shading shows model instability, not a thunderstorm probability. Model grid summaries report available cloud, rain, wind, storm and CAPE samples, including rain below the display threshold.
- Improved cloud-cover visual opacity and independent observed satellite infrared/visible controls. Experimental MTG accumulated flash area (LI AFA) overlay depicts satellite-observed optical emissions, not ground strikes. WMS capabilities are used to select the latest advertised product time when available; otherwise the default image is requested with time marked unverified. Layers report tile errors and stale advertised frame times. Observation layers are independent of the forecast timeline.

- Map-level Forecast / Observations / Combined controls, per-source status, real wettest/first thunderstorm forecast selection, and clipboard diagnostics. Combined mode now requests observation feeds by default; each remains independently switchable. Rain threshold resets to 0.1 mm/h in Combined/Observations modes. Darker model cloud shading is a numerical field, not actual cloud texture.
- EUMETView WMS endpoint now uses documented OGC /ows and WMS 1.3.0 with EPSG:3857. GeoColour and Cloud Type RGB selections are optional; provider tile and metadata responses still require browser verification. GeoColour attribution includes NASA. Review EUMETSAT product-specific licence and public display rights before production use.

## Known limits
- This is a development preview, not a verified production release. Browser and endpoint testing still required.
- OpenFreeMap public tiles have no SLA; verify rendering and attribution in the browser.
- Weather conditions are numerical model data, not observed radar, satellite imagery or lightning strikes. Grid sampling is coarse and changes with viewport size, not native model resolution. The map is bounded to avoid antimeridian and polar issues; full global tile-based weather coverage remains future work.
- Open-Meteo free API is for non-commercial use; review request accounting, public deployment and terms before scaling.
- Experimental EUMETSAT overlays are requested by default in Combined mode. Browser CORS, advertised timestamps, tile rendering, coverage and applicable usage conditions still require validation. A tile loading successfully does not establish the presence of clouds or lightning at any given location. No satellite observation playback yet.
- No verified real-time lightning feed or ground-strike locations, severe-weather alerts, satellite historical playback or 3D globe yet. Radar history selection is implemented, not automatic radar animation. RainViewer lists South African stations but live API availability and coverage for Gauteng have not been verified. Frame timestamps are composite generation times, not necessarily individual station observation times. Missing coverage and no precipitation are not equivalent.
- Viewport-seeded canvas wind trails, temperature labels, bottom forecast timeline, precipitation legend and full-screen control; browser performance testing pending.
- GitHub Pages must be enabled by the repository owner. Keep main unchanged until review and browser testing are complete.

## Next
Validate browser operation and South African data access. Add a provider abstraction, separately timestamped observed feeds and coverage masks; then evaluate GPU-based wind rendering and forecast point inspection.

Sources: https://open-meteo.com/en/docs and https://maplibre.org/maplibre-gl-js/docs/ and https://openfreemap.org/ and https://view.eumetsat.int/productviewer/productDetails/mtg_fd%3Air105_hrfi?v=default

Radar docs: https://www.rainviewer.com/api/weather-maps-api.html and https://www.rainviewer.com/api/transition-faq.html

Terrain attribution: https://github.com/tilezen/joerd/blob/master/docs/attribution.md

Storm and cloud references: https://open-meteo.com/en/docs ; https://view.eumetsat.int/productviewer/productDetails/mtg_fd%3Avis06_hrfi ; https://view.eumetsat.int/productviewer/productDetails/mtg_fd%3Ali_afa

## v0.6.2 observation diagnostics
- Selected-location RainViewer coverage mask pixel check via documented coverage PNG endpoint. Transparent means mapped coverage; black indicates absent coverage; errors or unexpected colours remain unknown. Coverage does not confirm station freshness. South African coverage is not verified.
- Current model age, stale indicator and refresh on returning to a hidden tab. Open-Meteo current values are model estimates, not observations.
- Experimental H SAF H63 satellite-estimated rainfall via EUMETView (msg_iodc:h63). Availability and public display licence unverified; advertised satellite frames older than two hours are hidden. No confirmed live local radar or lightning feed yet.
- Direct link to NWU Lekwena Radar for independent checking; no redistribution integration claimed.
Sources: https://www.rainviewer.com/api/weather-maps-api.html ; https://view.eumetsat.int/productviewer/productDetails/msg_iodc%3Ah63?v=default ; https://www.lekwenaradar.co.za/ ; https://open-meteo.com/en/docs

## v0.6.3 visual composition
- Combined startup mode enables satellite clouds, H63 satellite-estimated rain, optical lightning, observed radar, model wind and storm markers. Redundant model rain/cloud shading and radar coverage-mask shading are off by default, but remain independently selectable. The selected-location radar coverage diagnostic remains visible.
- H63 display-only smoothing requests a 12-pixel buffered WMS tile and crops the blurred image to its original footprint; blur is bounded to 0.75–3 source-image pixels. Original provider tiles are available via the Smooth visual edges toggle, and used as a fallback if processing fails. Interpolated colours and edges are not quantitative rain-rate estimates; this does not increase meteorological resolution. Native H63 sampling follows the MSG SEVIRI grid; no new observation is inferred.
- More subdued satellite opacity, light wind trails over imagery, fixed optical-lightning layer ordering and a collapsible diagnostics panel. JavaScript syntax and pure padding geometry tests passed; browser custom protocol, network rendering and visual quality remain unverified. Product redistribution rights must still be confirmed.
