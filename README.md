# Streamwatch

Live stream gauges, reservoirs, and tides on a 3D terrain map, with a timeline to replay the past week and look ahead at forecasts.

- `index.html` is the whole app. It runs in the browser and pulls public data directly from NOAA, USGS, Valley Water, and OpenFreeMap.
- To host it with GitHub Pages: Settings > Pages > Deploy from a branch > `main` / root.

## Data sources

- Stream and reservoir gauges, forecasts, and flood levels: NOAA National Water Prediction Service
- Santa Clara County reservoirs and rain gauges: Valley Water Surface Water Data API (preliminary telemetry, used under Valley Water's terms)
- Tides: NOAA CO-OPS
- Waterways and watersheds: NOAA National Water Model, USGS NLDI
- Rain and radar: NOAA, Iowa Environmental Mesonet
- Flood alerts: National Weather Service
- Basemap and terrain: OpenStreetMap, OpenFreeMap, AWS Terrain Tiles

Readings are preliminary and can be wrong. For warnings and emergency decisions, follow the National Weather Service.
