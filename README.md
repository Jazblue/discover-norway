# Discover Norway — Travel Magazine Website

A single-page, non-commercial travel-magazine prototype about Norway:
destination cards, photo lightbox, practical budget table, and an
interactive Leaflet + OpenStreetMap map with markers for 10 destinations.

## Open it

Double-click `index.html` (works from `file://`), or serve it locally:

```
cd C:\Users\Administrator\Documents\DiscoverNorway
python -m http.server 8000
# then open http://localhost:8000
```

## Contents

- **index.html** — the whole site (inline CSS + JS, no build step).
- **README.md** — this file.

## Map

The "Interactive Map & Destination Links" section uses [Leaflet 1.9.4](https://leafletjs.com/)
with OpenStreetMap tiles (CDN: unpkg). Markers: Oslo, Bergen, Tromsø, Ålesund,
Lofoten (Reine), Geirangerfjord, Stavanger, Molde, Sortland, Florø — click a
marker for its name. Destination links below the map open the same spots in
OpenStreetMap. Internet connection required for tiles/markers.

> Note: an earlier version embedded an OSM `<iframe>`, which renders blank
> behind ad-blockers/strict CSPs. Replaced with Leaflet, which renders reliably.

## Images & credits

All photos are hot-linked from Wikimedia Commons (CC BY / CC BY-SA / Unsplash
licences). Full credit table is in the "Image Credits & Licences" section of
the page. Internet connection required for photos to display.

## Ideas for later

- Expand to Sweden, Denmark, Finland, Iceland.
- Add a print-friendly stylesheet.
- Serve tiles/images locally for offline use.

## Viewing

- Live: https://jazblue.github.io/discover-norway/
- Repo: https://github.com/Jazblue/discover-norway
- Source kept locally at `C:\Users\Administrator\Documents\DiscoverNorway\`
