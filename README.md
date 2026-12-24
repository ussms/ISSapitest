# 🛸 ISS Live Tracker

Real-time International Space Station position tracker — updates every **5 seconds**.

![ISS Live Tracker Preview](https://i.imgur.com/placeholder.png)

## Features

- 🌍 Interactive dark-theme world map (Leaflet + OpenStreetMap/CARTO)
- 📡 Live ISS coordinates (latitude & longitude) from [open-notify.org](http://api.open-notify.org/iss-now.json)
- 🕒 UTC timestamp of each position fix
- ✨ Glowing animated ISS marker with trailing path
- ⚡ Auto-refreshes every 5 seconds
- 📱 Responsive layout — works on desktop and mobile

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Map | [Leaflet.js](https://leafletjs.com/) 1.9.4 |
| Tiles | [CARTO Dark Matter](https://carto.com/basemaps/) |
| ISS Data | [Open Notify API](http://api.open-notify.org/iss-now.json) |
| CORS Proxy | [allorigins.win](https://allorigins.win/) |

## Usage

Since this is a single HTML file with no build step, just open it:

```bash
# Option 1 — open directly in browser
open index.html

# Option 2 — serve locally (avoids any CORS quirks)
npx serve .
# or
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## API

Position data comes from the free, no-auth-required endpoint:

```
GET http://api.open-notify.org/iss-now.json
```

```json
{
  "message": "success",
  "timestamp": 1721548800,
  "iss_position": {
    "latitude": "12.3456",
    "longitude": "-78.9012"
  }
}
```

> The API recommends polling no faster than once per second. This tracker uses 5-second intervals.

## License

MIT
