# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Czech-language weather PWA in plain HTML, CSS and JavaScript, deployed to GitHub Pages. There is no package manager, build step, linter or test suite. Bootstrap, Bootstrap Icons, Chart.js and Leaflet come from CDNs.

UI strings, code comments and dates (`cs-CZ`) are Czech. Commit messages are English, in `feat:` / `fix:` / `chore:` form.

## Commands

```bash
python3 -m http.server 8000
```

```bash
node --check script.js
```

Verify changes in a browser. The service worker serves assets cache-first, so bypass or unregister it in DevTools while developing.

## Deployment constraints

- Use relative asset paths only: GitHub Pages serves the app from a subdirectory.
- When changing `script.js` or `style.css`, bump the `?v=N` query in **all** HTML pages and in `ASSETS_TO_CACHE` in `sw.js` together, and bump `CACHE_NAME`.
- When changing any file cached by `sw.js` (images and icons included), or adding a page, update `ASSETS_TO_CACHE` and bump `CACHE_NAME`. `cache.addAll` fails the whole install if one URL fails.

## Architecture

### One script for every page

All six HTML pages load the same `script.js`, a single `DOMContentLoaded` closure. It decides which page it is on by looking for DOM ids:

| Page | Marker id | Entry function |
| --- | --- | --- |
| `index.html` | `weather-data` | `fetchWeather` |
| `teploty.html` | `temperatureChart` | `fetchHistoricalData` |
| `dalsi-data.html` | `advanced-content` | `initAdvancedWeatherData` |
| `statistiky.html` | `stats-content` | `initStatsData` |
| `stroj-casu.html` | `time-machine-content` | `initTimeMachineData` |
| `astro.html` | `astro-content` | `initAstroData` |

Because the code is shared, guard every element lookup: most ids exist on one page only.

A new page or location-aware feature has to be wired into several dispatch points: `handleLocationClick`, `refreshWeatherData` (including its `search-result` branch), `handleSearch`, `fetchSuggestions`, `enableAddButton`, `setupAddLocationButton`, and the initial-load block for the page.

`refreshWeatherData()` runs at the end of the closure on every page, and again on the header button and when data is older than 10 minutes.

### `handleSearch` and `fetchSuggestions` are defined twice

Both are declared as functions and then **reassigned** further down in `script.js`. Only the later assignments run; edit those.

### Location state (localStorage)

- `weatherLocation`: `plzen`, `krimice`, `cheznovice`, `custom-<index>`, `geolocation` or `search-result`
- `customLocations`: array of `{name, lat, lon}`; keys are positional, so removing one shifts the later ones
- `geoData`, `lastSearchData`: coordinates behind `geolocation` and `search-result`

`renderLocationButtons` rebuilds every `.btn-group[aria-label="Location Selection"]`, replacing the static buttons in the HTML. The `btnPlzen*` element references taken at startup are therefore stale.

### Markup and styling

Header, side menu and location bar are copied into each HTML page, along with an inline menu script; change them in all pages. Some pages have their own inline logic too (`setHistoryDate` in `stroj-casu.html`, the lifestyle toggle in `index.html`).

`updateTheme(temperature)` sets the CSS custom properties that color the app, and `updateBackground(weatherCode)` picks the photo. Subpages get both through `syncAmbientWeather`.

`header.css` and `rainviewer.json` are not referenced by the app; header styles belong in `style.css`.

## External APIs (all keyless)

Open-Meteo (forecast, archive, geocoding), Nominatim (reverse geocoding), RainViewer (radar; build tile URLs from the frame `path` in the API response), OpenStreetMap tiles, NOAA SWPC (Kp index), wheretheiss.at (ISS position).

The Open-Meteo archive lags by about five days.
