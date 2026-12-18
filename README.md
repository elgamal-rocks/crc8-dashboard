# CRC-8 core dashboard

Static web page with µCT slices, an interactive 3D viewer and GeoDict results for two CO2CRC Otway CRC-8 core pieces (Paaratte Fm, 1503.9 m and 1509.9 m). Samples courtesy of Catherine Spurin and Sally Benson (Stanford).

Open `index.html` through any static web server (GitHub Pages, `python -m http.server`). The 3D viewer (`viewer.html`) loads `vol/meta.json` and the PNG volume stacks, so it does not work when opened straight from disk.
