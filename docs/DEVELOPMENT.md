# AtmosV0id v0.1.0 — Development foundation

## Run
Open index.html via a local HTTP server (for example, python -m http.server 8080) or deploy via GitHub Pages. Internet access is required for the MapLibre CDN, demo map tiles and Open-Meteo API. No credentials or build step are required.

## Implemented
- MapLibre interactive map, initially centred on Johannesburg.
- 25 fixed sample coordinates over Gauteng, retrieved from Open-Meteo in a batched request.
- Independent model cloud cover, model precipitation and temperature sample layers.
- Canvas wind particles using inverse-distance weighted interpolation of model winds. Motion is visually accelerated, not a real-time air parcel trajectory.
- Click-to-inspect model conditions, manual refresh and a 15-minute refresh interval.
- Model valid time and errors displayed; previous grid data retained if a refresh fails.

## Known limits
- This is a development preview, not a verified production release. Browser and endpoint testing still required.
- The map uses MapLibre demo tiles, not a production-grade regional basemap. Validate tile usage rights and coverage before public rollout.
- Weather conditions are numerical model data, not observed radar, satellite imagery or lightning strikes. Grid sampling is coarse and limited to Gauteng; inspection works elsewhere where the forecast API provides data.
- Open-Meteo free API is for non-commercial use; review request accounting, public deployment and terms before scaling.
- No live lightning, satellite, radar, severe-weather alerts, historical playback or 3D globe yet.
- GitHub Pages must be enabled by the repository owner. Keep main unchanged until review and browser testing are complete.

## Next
Validate browser operation and South African data access. Replace demo map with licensed production basemap; add a provider abstraction, separately timestamped observed feeds and coverage masks; then evaluate GPU-based wind rendering and forecast timeline.

Sources: https://open-meteo.com/en/docs and https://maplibre.org/maplibre-gl-js/docs/
