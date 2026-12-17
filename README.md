# nbfloodmap

Real-time river water levels for New Brunswick: flood stations, forecasts and historical flood extents on one interactive map.

**Live:** [flood.nbapps.ca](https://flood.nbapps.ca) · **Source:** [github.com/jtgis/nbfloodmap](https://github.com/jtgis/nbfloodmap) · Part of [nbapps.ca](https://nbapps.ca)

> **Disclaimer:** This is an unofficial community project. For official flood information, always check the [GeoNB River Watch](https://geonb.snb.ca/rwm/#en).

---

## Features

- **Live station markers**: each station is coloured by its flood risk level (normal, advisory, watch, warning, flood).
- **Water level charts**: observed levels, FEWS-NB forecasts and Water Survey of Canada real-time readings over a ±2 day window.
- **Historical flood extents**: switch on the 1973, 1976, 1987, 2008 and 2018 flood events one at a time.
- **Station list**: sort by location, name or risk level.
- **Flood summary table**: every station's status at a glance.
- **Place names**: the NB boundary and 44 city and town labels that show or hide with zoom.
- **Basemaps**: Esri World Imagery (default) or OpenStreetMap.
- **Auto-refresh**: the data reloads every 10 minutes while the page is open.

## Data sources

| Source | Provider | What it provides |
|--------|----------|------------------|
| [GeoNB River Watch](https://geonb.snb.ca/rwm/#en) | Province of New Brunswick, Environment and Local Government | Flood thresholds, forecast water levels, station details |
| [Water Survey of Canada](https://wateroffice.ec.gc.ca/) | Environment and Climate Change Canada | Real-time gauge readings (EC GeoMet OGC API) |
| [GeoNB Historical Floods](https://geonb.snb.ca/arcgis/rest/services/GeoNB_ENV_Historical_Floods/MapServer) | Province of New Brunswick | Historical flood extents and limits, 1973–2018 |
| [Canada Province Boundary](https://services6.arcgis.com/MgHatnn8VBHh0mIt/ArcGIS/rest/services/Canada_Province_Boundary/FeatureServer) | ArcGIS Online | New Brunswick boundary |
| [Esri World Imagery](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer) | Esri | Satellite basemap |
| [OpenStreetMap](https://www.openstreetmap.org/) | OpenStreetMap contributors | Street basemap |

All data stays the property of its providers and is used under their terms.

## How it works

A static page on GitHub Pages with no server and no build step. When the page opens, the browser reads every source above directly from its public API, then redraws the map and charts every 10 minutes.

- **[Leaflet 1.9.4](https://leafletjs.com/)** with **[Leaflet.markercluster 1.5](https://github.com/Leaflet/Leaflet.markercluster)**: the map and station markers.
- **[Esri Leaflet 3.0](https://esri.github.io/esri-leaflet/)**: historical flood layers from the GeoNB MapServer.
- **[Chart.js 4.4](https://www.chartjs.org/)** with **[chartjs-adapter-date-fns](https://github.com/chartjs/chartjs-adapter-date-fns)**: water level charts, with small plugins for the zone fills, thresholds and the NOW line.
- **Vanilla JavaScript**: each file is a plain script that exposes one global (`FloodData`, `FloodMap`, ...), so the page also works when opened straight from disk.

## Project structure

```
├── index.html          # page markup
├── favicon.svg         # tab icon (matches the nbapps.ca logo)
├── css/style.css       # the whole theme (shared nbapps.ca look)
└── js/
    ├── utils.js        # shared helpers
    ├── alerts.js       # alert levels and colours
    ├── data.js         # data fetching (GeoNB XML + WSC API)
    ├── map.js          # Leaflet map, markers, overlays, place labels
    ├── list.js         # station list panel
    ├── chart.js        # water level charts
    └── app.js          # start-up and UI wiring
```

## Running locally

Open `index.html` in a current browser, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

All data is fetched from public APIs at runtime, so you need an internet connection. Works in current Chrome, Firefox, Edge and Safari.

## Acknowledgements

- **Government of New Brunswick**, for making flood monitoring data public through GeoNB.
- **Environment and Climate Change Canada**, for the Water Survey of Canada real-time data.
- **[NB Fire Map](https://fire.nbapps.ca)**, for the interface design and the place-name data.
- **Leaflet, Chart.js and Esri**, for the open-source libraries.
- **OpenStreetMap contributors**, for the street map.

## License

[MIT](LICENSE). The data belongs to its providers and is subject to their terms.
