# Vaughan Historical Aerials Viewer

Interactive, Leaflet-based viewer for historical aerial imagery of the City of Vaughan, Ontario.

This site lets people explore historical imagery from 1860 and aerial photographs from 1954 onward using York Region map services. It provides a lightweight, easy-to-use alternative to the official York Region map viewer.

## Key features

- View historical and aerial imagery of Vaughan from 1860, 1954, 1970, 1978, 1988, 1995, 1999, 2005, 2012, and 2025
- Year dropdown (2025 selected by default) to switch imagery
- Standard map navigation (pan, zoom) powered by Leaflet
- AGS2-based York Region WMS aerial layers for 1970 through 2025
- Lightweight HTML, CSS, and JavaScript implementation for better mobile stability

## How it works

- The site uses Leaflet to display an OpenStreetMap base map and York Region imagery layers.
- Years 1970 through 2025 use the AGS2 York Region WMS service at `ags2.yorkmaps.ca`.
- The 1860 county map and 1954 aerial imagery use York Region ArcGIS REST map services.
- The year dropdown is initialized to 2025. Choose another year to replace the active imagery layer.
- Navigation and controls behave like typical web mapping applications (drag to pan, scroll or buttons to zoom).

## Usage

- Go to vaughan-aerials.github.io on a browser 
- Open `index.html` in a browser or view the site via GitHub Pages (this repo is set up as a GitHub Pages site).
- On mobile, the site aims to be more stable than the official York Region viewer, but performance depends on device and connection.

## Data & attribution

- The imagery is provided by York Region through AGS2 WMS and ArcGIS REST map services. This project uses those services but is not maintained or operated by York Region.
- The base map is provided by OpenStreetMap.

## Not affiliated

This project is NOT affiliated with York Region or any government organization. It is a one-developer, community-focused viewer provided "as-is" to make Vaughan's historical aerials more accessible to the public.

## Tech stack

- HTML, CSS, JavaScript
- Leaflet (mapping library)
- York Region AGS2 WMS and ArcGIS REST map services (imagery sources)
- OpenStreetMap (base map)

## Troubleshooting & notes

- If imagery does not load for a selected year, check your network connection — the site fetches data from York Region's map services.
- If a layer crashes the browser on certain mobile devices, try a different browser or reduce browser memory usage.

## Contributing

- This is a small community project. If you'd like to contribute (fixes, improvements, accessibility tweaks), open an issue or a pull request.

## Credits

- Special thanks to [bryan7ran](https://github.com/bryan7ran) for [pull request #1](https://github.com/Vaughan-aerials/vaughan-aerials.github.io/pull/1), which updated the York Region WMS endpoint from `ww3.yorkmaps.ca` to `ags2.yorkmaps.ca` and restored the aerial imagery layers.

## License
Open Source 2026 Vaughan Aerials. All rights reserved
## Contact

- Repo: https://github.com/Vaughan-aerials/vaughan-aerials.github.io

---
Open Source  2026 Vaughan Aerials. All rights reserved
 
