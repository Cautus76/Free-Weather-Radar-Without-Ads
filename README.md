# TomatPlay Meteo — Free Weather Radar Without Ads

A clean, ad-free, real-time precipitation radar and weather forecast web application built with React, TypeScript, Tailwind CSS, Leaflet, and Express.

Repository: [`Cautus76/Free-Weather-Radar-Without-Ads`](https://github.com/Cautus76/Free-Weather-Radar-Without-Ads)

## Features

- **Real-Time Precipitation Radar & Satellite Clouds**:
  - **Czechia & Central Europe**: ČHMÚ Open Data composite radar (`CAPPI 2 km` / `MAXZ`) with 2-hour history and +60-minute forecast, temperature-aware rain/snow styling, and EUMETSAT advected cloud layers.
  - **Global Coverage**: Automatic **RainViewer** precipitation radar fallback for locations worldwide outside ČHMÚ extent.
- **Weather Forecast (`yr.no`)**: MET Norway Locationforecast 2.0 providing current conditions, 12-hour timeline, and 3-day outlook.
- **Global Location Search & Persistence**:
  - Search any city, village, or town worldwide via OpenStreetMap Nominatim, use browser geolocation, or enter custom coordinates.
  - Saved location persists automatically via `localStorage`, a 1-year cookie fallback, and shareable URL query parameters (`?lat=...&lon=...&name=...`).
  - Quick **Center** button in the top-right corner of the map to fly back to the saved location.
- **Automatic Local Time & Multi-Language UI**:
  - Resolves the target location's exact IANA timezone (DST-aware) so the header clock, radar timeline, and forecast days always reflect local time at the selected place.
  - Automatically switches UI language, regional date/time format (`en-US` 12-hour AM/PM vs. `en-GB` 24-hour, etc.), wind compass labels, weather descriptions, and localized place/region names across **21 languages** in **35 regional variants** (`cs-CZ`, `sk-SK`, `en-US`, `en-GB`, `en-AU`, `en-CA`, `en-NZ`, `en-IE`, `de-DE/AT/CH`, `pl-PL`, `fr-FR/CA/BE/CH`, `es-ES/419`, `it-IT`, `pt-PT/BR`, `nl-NL/BE`, `nb-NO`, `sv-SE`, `da-DK`, `fi-FI`, `hu-HU`, `hr-HR`, `uk-UA`, `tr-TR`, `ja-JP`, `ko-KR`, `zh-CN/TW`), with manual override in Settings.
- **Subpath-Ready**: Preconfigured with relative asset paths (`./assets/`) and `/api` + `/meteo/api` routing so it runs seamlessly both at `/` and under `/meteo/`.

## Quick Start (Local Development)

Requires **Node.js 22+**.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### Production Build

```bash
npm run build
NODE_ENV=production PORT=3000 npm start
```

## Deployment

### 1. Render.com (One-Click Blueprint)

This repository includes `render.yaml`:
1. Push your repository to GitHub (`Cautus76/Free-Weather-Radar-Without-Ads`).
2. In Render, choose **New → Blueprint**, select the repository, and click **Apply**.
3. Render builds with `npm ci && npm run build` and starts `NODE_ENV=production node server.ts` (free plan supported).

### 2. Static Hosting + Separate Backend

Any static web host can serve the compiled frontend from `dist/` while fetching radar tiles and forecasts from your Node backend (CORS is enabled on the backend):

1. Deploy the repository to Render (or any Node.js host) to get your API URL, e.g. `https://your-service.onrender.com`.
2. Build the frontend (`npm run build`) and upload the contents of `dist/` to your web root or `/meteo/` subfolder.
   - Either build with `VITE_API_BASE=https://your-service.onrender.com/api npm run build`, **or**
   - Set the API base directly in the uploaded `dist/index.html`:
     ```html
     <meta name="meteo-api-base" content="https://your-service.onrender.com/api" />
     ```

### 3. VPS with Nginx Subpath (`/meteo`)

Run the Node server on port `3000` (e.g., via `pm2` or `systemd`) and proxy `/meteo`:

```nginx
location /meteo {
  proxy_pass http://127.0.0.1:3000;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | HTTP server port | `3000` |
| `NODE_ENV` | Set to `production` to serve `dist/` | development |
| `CORS_ORIGIN` | Allowed CORS origin for `/api` routes | `*` |
| `VITE_API_BASE` | Optional build-time API base URL for static hosting | auto (`/api` or `/meteo/api`) |

## Data Sources

- **ČHMÚ Open Data** — Czechia radar composites (`CAPPI`, `MAXZ`)
- **EUMETSAT** — Satellite cloud cover imagery
- **RainViewer** — Global precipitation radar fallback
- **MET Norway (`yr.no`)** — Locationforecast 2.0 weather data
- **OpenStreetMap Nominatim** — Location search and reverse localization
- **Open-Meteo** — Coordinate-to-IANA timezone lookup
