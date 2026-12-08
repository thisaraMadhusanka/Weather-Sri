# Weather Sri — වෙදර් ශ්‍රී

**Live weather for Sri Lanka** — animated rain radar, satellite imagery, wind
flow, global cyclone tracking and 14-day forecasts, in English and Sinhala.
A free educational project: explore live weather data, storm tracks and wind
patterns on one interactive map.

### 🔴 Live app → https://thisaramadhusanka.github.io/Weather-Sri/

![Weather Sri — live map with cyclone tracking](docs/screenshots/map-storms.jpg)

## Screenshots

| Live map & storms | Rain radar (fullscreen) | Satellite view |
|---|---|---|
| ![Map with named cyclones and wind speeds](docs/screenshots/map-storms.jpg) | ![Fullscreen satellite rain estimate with cyclone swirl](docs/screenshots/radar-fullscreen.jpg) | ![Satellite map with warnings and storm tracks](docs/screenshots/satellite-view.jpg) |

## Features

- **Live weather map** — animated rain radar on a blue scale, animated
  satellite frames, smooth GSAP crossfades between frames, fullscreen mode
- **Wind flow** — particle streaks driven by a real model wind grid; flow
  swirls cyclonically around active storms (counter-clockwise in the northern
  hemisphere, clockwise in the southern), with the eye kept clear
- **Global cyclone tracking** — every active tropical system worldwide with
  its name, maximum wind speed, past + forecast track, forecast cone and
  affected areas
- **Your location** — with permission, your place's full report appears at the
  top; all 9 provinces and 25 districts selectable
- **Forecasts** — next-12-hours strip (with wind per hour) and a 14-day
  outlook that follows *your* district, not a fixed city
- **Bilingual** — English by default, full Sinhala (සිංහල) ON/OFF mode
- **Always live** — no server, no API keys; data refreshes automatically
  while the app is open (radar 5 min · weather 10 min · storms 30 min).
  Anything shown from a snapshot is labelled with its date.

## Data sources & licences

| Source | Used for | Terms |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Forecasts, current weather, wind grid | CC BY 4.0 |
| [RainViewer](https://www.rainviewer.com/api.html) | Rain radar frames | Free API, attribution required |
| [NASA GIBS / IMERG](https://www.earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs) | Satellite rain estimate, cloud imagery | NASA Earthdata (public) |
| [Esri World Imagery](https://www.arcgis.com) | Satellite basemap | Esri terms, attribution in-app |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Street basemap & labels | © OpenStreetMap contributors, ODbL |
| [GDACS](https://www.gdacs.org) | Global tropical-cyclone events & severity | GDACS (UN/EC) public data |
| JTWC (via GDACS / storm feeds) | Cyclone tracks & intensities | Public agency data |

## Libraries

| Library | Used for | Licence |
|---|---|---|
| [Leaflet](https://leafletjs.com) | Map engine | BSD-2-Clause |
| [GSAP](https://gsap.com) | Smooth scrolling & radar crossfades | GreenSock standard licence (free) |
| [Meteocons](https://meteocons.com) by Bas Milius | Animated weather icon style | MIT |

## Run locally

It's a single self-contained file — no build step:

```bash
git clone https://github.com/thisaraMadhusanka/Weather-Sri.git
# open index.html in any browser, or serve it:
python3 -m http.server
```

## Notes

- Forecasts are model data (ICON/GFS family via Open-Meteo) — for official
  warnings always follow the Sri Lanka Department of Meteorology.
- Educational project; not affiliated with any meteorological agency.

## Version

**v1.0** — first public release (December 2026).
