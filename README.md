<p align="center">
  <img src="docs/banner.svg" alt="Weather Sri — live weather for Sri Lanka" width="100%">
</p>

<p align="center">
  <a href="https://thisaramadhusanka.github.io/Weather-Sri/"><img src="https://img.shields.io/badge/🔴_LIVE-Open_the_app-0ea5e9?style=for-the-badge" alt="Live app"></a>
  <img src="https://img.shields.io/badge/version-1.0-2563eb?style=for-the-badge" alt="Version 1.0">
  <img src="https://img.shields.io/badge/data-100%25_free-16a34a?style=for-the-badge" alt="100% free data">
  <img src="https://img.shields.io/badge/API_keys-none-f59e0b?style=for-the-badge" alt="No API keys">
</p>

**Weather Sri (වෙදර් ශ්‍රී)** is a free, educational, mobile-first weather app for
Sri Lanka: a live interactive map with animated rain, wind flow and worldwide
cyclone tracking, plus full weather reports for every province, district and
town — in **English and Sinhala**.

### 🔴 Live app → **https://thisaramadhusanka.github.io/Weather-Sri/**

![Weather Sri — live map with cyclone tracking](docs/screenshots/map-storms.jpg)

## ✨ Features

1. **Live rain map** — satellite rain estimate (NASA IMERG) recoloured onto one
   blue scale; auto-switches sources so Sri Lanka always has coverage
2. **Animated timeline** — play/pause, scrub, jump-to-latest and a follow-live
   mode that keeps advancing as new frames arrive (Zoom Earth-style)
3. **Wind flow** — animated particles from a real model wind grid, flowing
   around the island and swirling cyclonically around active storms
4. **Global cyclone tracking** — every active tropical system on Earth with
   its name, maximum wind speed, one clean forecast path and affected areas
5. **Your exact location** — with permission, your town (not just district)
   and its full report appear first; the map marks only your position
6. **Town search** — Google-Maps-style autocomplete for ~85 Sri Lankan towns
   (plus online geocoding); pick one and its whole report loads
7. **Reports everywhere** — all 9 provinces and 25 districts, opening in place
8. **Next 12 hours** — hour-by-hour conditions with wind speed & direction
9. **14-day forecast** — follows *your* district/town, never a fixed city
10. **Three basemaps** — Satellite, Streets and Dark, plus fullscreen map mode
11. **Bilingual** — English by default, one-tap full Sinhala (සිංහල) mode
12. **Always honest** — live data labelled live; anything from a dated
    snapshot is labelled with its date, never passed off as live
13. **Zero backend** — one self-contained HTML file; no server, no build
    step, no API keys, nothing to pay for

## 📸 Screenshots

| Live map & storms | Rain radar (fullscreen) | Satellite view |
|---|---|---|
| ![Map with named cyclones and wind speeds](docs/screenshots/map-storms.jpg) | ![Fullscreen satellite rain estimate with cyclone swirl](docs/screenshots/radar-fullscreen.jpg) | ![Satellite map with warnings and storm tracks](docs/screenshots/satellite-view.jpg) |

## 🌐 Data sources & licences

| Source | Used for | Terms |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Forecasts, current weather, wind grid, geocoding | CC BY 4.0 |
| [RainViewer](https://www.rainviewer.com/api.html) | Rain radar (where it has coverage) | Free API, attribution required |
| [NASA GIBS / IMERG](https://www.earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs) | Satellite rain estimate, cloud imagery | NASA Earthdata (public) |
| [Esri World Imagery](https://www.arcgis.com) | Satellite basemap | Esri terms, attribution in-app |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Street basemap & labels | © OpenStreetMap contributors, ODbL |
| [GDACS](https://www.gdacs.org) | Global tropical-cyclone events & severity | GDACS (UN/EC) public data |
| JTWC (via GDACS / storm feeds) | Cyclone tracks & intensities | Public agency data |

## 🧩 Libraries

| Library | Used for | Licence |
|---|---|---|
| [Leaflet](https://leafletjs.com) | Map engine | BSD-2-Clause |
| [GSAP](https://gsap.com) | Smooth scrolling & radar crossfades | GreenSock standard licence (free) |
| [Meteocons](https://meteocons.com) by Bas Milius | Animated weather-icon style | MIT |

## 🚀 Run locally

It's a single self-contained file — no build step:

```bash
git clone https://github.com/thisaraMadhusanka/Weather-Sri.git
# open index.html in any browser, or serve it:
python3 -m http.server
```

## ⚠️ Notes

- Forecasts are model data (ICON/GFS family via Open-Meteo) — for official
  warnings always follow the Sri Lanka Department of Meteorology.
- IMERG is a satellite *estimate* with a few hours' latency; the app labels
  its frames with their real observation time.
- Educational project; not affiliated with any meteorological agency.

## 🏷️ Version

**v1.0** — first public release (December 2026).
