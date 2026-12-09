# 🌦️ Weather Sri — Live Radar, Wind & Cyclone Tracker for Sri Lanka

![Version](https://img.shields.io/badge/version-1.0-blue)
![Platform](https://img.shields.io/badge/platform-web%20(HTML%20%2B%20JS)-brightgreen)
![License](https://img.shields.io/badge/data-open%20sources-orange)

**Weather Sri** is a map-first weather app for Sri Lanka: live rain radar, animated wind,
global cyclone tracking, town-by-town forecasts and a full English / Sinhala interface —
all in a single self-contained `index.html` with no build step and no API keys.

## 📸 Screenshots

<p align="center">
  <img src="images/desktop-home.jpg" width="720" alt="Weather Sri on desktop — live report for Colombo with hourly strip">
</p>
<p align="center">
  <img src="images/desktop-radar.jpg" width="720" alt="Weather Sri live map on desktop — satellite rain radar and a cyclone track over the Indian Ocean">
</p>
<p align="center">
  <img src="images/mobile-home.png" width="240" alt="Weather Sri on mobile — home report with the weather bot">
  <img src="images/mobile-news.jpg" width="240" alt="Weather Sri on mobile — Weather News section with Sri Lanka headlines">
</p>

---

## ✨ Features

1. **Live rain radar** — NASA GIBS **IMERG** satellite rain estimate as the primary rain
   layer for Sri Lanka (RainViewer's composite has no ground-radar coverage over the
   island, which the app detects automatically: it probes a real RainViewer tile over
   Sri Lanka on every refresh and switches sources by itself if echoes ever appear).
2. **Zoom-true rain** — rain intensity is alpha-graded, so light rain stays translucent
   and only heavy rain is solid; the rain stays locked to its real geographic cells at
   every zoom level instead of smearing into a blanket.
3. **Animated timeline** — play/pause, a tick scrubber and a **LIVE** button; frames run
   in calendar-aligned 6-hour blocks (00–06, 06–12, 12–18, 18–00 local) at 30-minute
   steps, the block advances on its own every 10 minutes (and on tab-return /
   reconnect), with smooth crossfades and a hold on the newest frame, Zoom Earth style.
4. **Satellite & basemaps** — animated satellite cloud layer plus three basemaps:
   Satellite (Esri World Imagery), Streets (OpenStreetMap) and Dark.
5. **Animated wind flow** — live wind particles driven by a real Open-Meteo wind grid
   over the region, colour-coded by speed, following the December NE monsoon.
6. **Global cyclone tracking (GDACS, live)** — every active tropical cyclone worldwide
   with its name, maximum wind speed, a spinning cyclone icon, **one clean solid track
   with dots**, a forecast cone and affected areas. If the live feed is unreachable, a
   clearly-labelled dated snapshot is shown instead (8 Dec 2026: Cyclonic Storm SIX,
   Intense Tropical Cyclone Bertrand, Tropical Cyclone Xavier).
7. **Town search, Google-Maps style** — type and get auto-suggestions from ~85 Sri
   Lankan towns (plus online geocoding for smaller places); picking a town loads its
   full report and drops a marker on the map.
8. **Exact device location** — GPS/network position is reverse-geocoded to the town
   you are actually in (e.g. **Baddegama**, not just the nearest district), shown as a
   red dot with an accuracy ring; tap it for that spot's live weather details.
9. **Full local report** — current conditions, a next-12-hours strip and a 14-day
   forecast with temperature-range bars for the selected town or your own location.
10. **Animated weather icons** — Meteocons animated SVG icons across the report,
    the hourly strip and the forecast list.
11. **English / Sinhala** — one toggle switches the whole app, including storm names,
    alerts and map labels.
12. **Met Dept alert banner** — the current Sri Lanka Meteorological Department
    warning, shown with the report.
13. **Fast, lazy loading** — the report section loads first; the map boots only when
    you scroll near it, with preconnected tile/data hosts for a fast first paint.
    Fully responsive: phone layout and a dedicated wide desktop layout.

---

## 🛰️ Data sources & licences

| Source | Used for | Terms |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Forecasts, hourly/daily data, wind grid, geocoding | CC BY 4.0 |
| [NASA GIBS / IMERG (GPM)](https://gibs.earthdata.nasa.gov) | Satellite rain-estimate tiles, satellite imagery | NASA Earthdata (free & open) |
| [RainViewer](https://www.rainviewer.com/api.html) | Radar/satellite frames where coverage exists | Free API, attribution required |
| [GDACS](https://www.gdacs.org) | Live global tropical-cyclone events, tracks, alerts | Free & open (UN / European Commission) |
| [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9) | Satellite basemap | Esri attribution required |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Streets basemap | © OpenStreetMap contributors, ODbL |
| [Leaflet 1.9.4](https://leafletjs.com) | Map engine (inlined, no CDN) | BSD-2-Clause |
| [Meteocons](https://meteocons.com) | Animated weather icons | MIT (Bas Milius) |
| Google Fonts — Plus Jakarta Sans, Noto Sans Sinhala | Typography | SIL Open Font License 1.1 |

The site icon (`assets/favicon.svg` + PNG set) is an original cyclone-spiral mark
drawn for this project.

---

## 🛠️ Tech

- **Single file** — one `index.html` (Leaflet inlined; no build step, no backend,
  no API keys). Open it in any modern browser or serve it statically.
- Live data is fetched in the browser from the free sources above; when a feed is
  unreachable the app falls back to a clearly-labelled dated snapshot rather than
  presenting old data as live.

## 🚀 Run it

- **Live site:** open the GitHub Pages deployment of this repo.
- **Locally:** `python3 -m http.server` in this folder, then visit
  `http://localhost:8000` — or simply open `index.html` in a browser.

---

## 📦 Release — v1.0 (9 Dec 2026)

First public release:

- IMERG-primary rain radar with automatic RainViewer coverage detection
- Zoom-true, alpha-graded rain rendering (no smearing at city zoom)
- Live-advancing timeline with LIVE hold, crossfades and 10-minute auto-refresh
- GDACS live cyclone tracks — one anchored, solid path per storm with dots and cone
- Town search with auto-suggest and exact device-location town names
- Site icon (SVG favicon + PNG / Apple touch set)
- Smoother zooming: tiles no longer churn mid-gesture, and the map can no
  longer open zoomed out to a repeating world (min zoom + settled re-fit)

---

<sub>Developed by <a href="https://github.com/thisaraMadhusanka">Madhusanka</a> · <a href="https://thisaramadhusanka.github.io/Weather-Sri/">Live site</a></sub>
