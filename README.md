# Cozy Cafe Finder

A web app for finding cafés near you, with a map, filters and voice search.

![JavaScript](https://img.shields.io/badge/JavaScript-plain-f7df1e) ![Google Maps](https://img.shields.io/badge/Google%20Maps-Places%20API-4285f4) ![License](https://img.shields.io/badge/license-MIT-green)

## Features

- Cafés around your location on an interactive map
- Search by name, by typing or by voice
- Filter by minimum rating, distance (1 to 10 km) and open now
- Sort by distance, rating or name
- Save favourites, which stay in your browser
- Light and dark themes

## Run it locally

You need a Google Maps API key with the **Maps JavaScript API** and **Places API** enabled.

1. Clone the repository:
   ```bash
   git clone https://github.com/HeliGitGenius/cafe-finder-app.git
   cd cafe-finder-app
   ```
2. In `index.html`, find the line that loads `maps.googleapis.com` and put your own key after `key=`.
3. Start a local server and open http://localhost:5500:
   ```bash
   python -m http.server 5500
   ```
4. Allow location access when the browser asks.

Restrict your key to your own website in the Google Cloud console, and don't commit it.

## Files

| File | What it does |
|---|---|
| `index.html` | Page layout and Google Maps loader |
| `script.js` | Map, search, filters, favourites and voice search |
| `styles.css` | Layout and themes |

## Built with

HTML, CSS, JavaScript, Google Maps JavaScript API, Places API and the Web Speech API.

## License

[MIT](LICENSE)
