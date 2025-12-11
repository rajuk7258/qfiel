# QField-like Web App — Starter (PWA)

This is a small starter project that demonstrates a browser-based QField-like workflow:
- Leaflet map with editing (Leaflet.draw)
- Import KML/GeoJSON/CSV/Shapefile/GeoTIFF/GeoPackage (basic)
- Basic measurement (turf.js)
- Export GeoJSON and Shapefile (via shp-write)
- Simple project save/open (JSON bundle)
- PWA manifest + simple service worker

Notes:
- This starter uses CDN libraries and is intended as a starting point. For production, bundle dependencies with a build tool (Vite/webpack) and use server-side processing for large files.
- GeoPackage read support uses geopackage-js. Writing full GeoPackage files in-browser is non-trivial; geopackage-js can be used to create GeoPackage but may require more code and memory.
- For real zip packaging use JSZip or a server-side packager.

Files:
- index.html — main app
- manifest.json — PWA manifest
- service-worker.js — simple cache
