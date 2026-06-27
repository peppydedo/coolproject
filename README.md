# coolproject — Live Temperature Dashboard

A sleek, single-file weather dashboard that resolves any city name to real-time temperature data, renders an animated weather scene, and pins the location on an interactive dark-mode world map.

**Live site:** https://peppydedo.github.io/coolproject/

---

## Features

- **City search** — type any city name and press Enter or click *Check Weather*
- **Live temperature** — fetches current conditions from the Open-Meteo API (no API key required)
- **Weather animations** — SVG animations for Clear Sky, Partly Cloudy, Overcast, Rain, Snow, Fog, and Thunderstorm conditions
- **Temperature colour coding** — blue (≤0 °C) → cyan (≤15 °C) → emerald (≤28 °C) → orange (above)
- **Interactive world map** — Leaflet.js with CartoDB dark tiles, panning to the searched city with a cyan pin
- **Error handling** — graceful loading states and user-friendly messages for unknown cities or network failures
- **Zero dependencies** — Tailwind CSS via CDN, Leaflet via CDN; no build step needed

---

## Run locally

No build tools required — just open the file in any modern browser:

```bash
# Clone
git clone https://github.com/peppydedo/coolproject.git
cd coolproject

# Open directly
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

Or serve with any static server:

```bash
npx serve .
# → http://localhost:3000
```

---

## Deployment

The site is deployed automatically to **GitHub Pages** via a GitHub Actions workflow (`.github/workflows/deploy.yml`) on every push to `main`.

To enable for the first time:
1. Go to **github.com/peppydedo/coolproject/settings/pages**
2. Set Source to **GitHub Actions**
3. Save — the next push will deploy automatically

---

## APIs used

| API | Purpose | Key required |
|-----|---------|--------------|
| [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api) | City name → latitude/longitude | No |
| [Open-Meteo Forecast](https://open-meteo.com/en/docs) | Live temperature + WMO weather code | No |
| [CartoDB Dark Matter](https://carto.com/basemaps/) | Dark map tiles via Leaflet | No |
