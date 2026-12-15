
Interactive, Leaflet-based viewer for historical aerial imagery of the City of Vaughan, Ontario.
This site lets people explore aerial photographs dating back to 1954 using York Region WMS layers. It was built by a single developer to provide a lightweight, easy-to-use alternative to the official York Region map viewer.
This site lets people explore historical imagery from 1860 and aerial photographs from 1954 onward using York Region map services. It provides a lightweight, easy-to-use alternative to the official York Region map viewer.
## Key features
 View aerial imagery of Vaughan (1954 → present) using York Region WMS layers
 Year selector button (default year: 2025) with a dropdown to pick a year
- View historical and aerial imagery of Vaughan from 1860, 1954, 1970, 1978, 1988, 1995, 1999, 2005, 2012, and 2025
- Year dropdown (2025 selected by default) to switch imagery
- Standard map navigation (pan, zoom) powered by Leaflet
- AGS2-based York Region WMS aerial layers for 1970 through 2025
- Lightweight HTML, CSS, and JavaScript implementation for better mobile stability
## How it works
 The site uses Leaflet to display a base map and overlay York Region WMS layers for aerial imagery.
 A button shows the current year (default: 2025). Click it to open a dropdown, choose a year, and the selected aerial layer will load.
- The site uses Leaflet to display an OpenStreetMap base map and York Region imagery layers.
- Years 1970 through 2025 use the AGS2 York Region WMS service at `ags2.yorkmaps.ca`.
- The 1860 county map and 1954 aerial imagery use York Region ArcGIS REST map services.
- The year dropdown is initialized to 2025. Choose another year to replace the active imagery layer.
- Navigation and controls behave like typical web mapping applications (drag to pan, scroll or buttons to zoom).
## Usage
## Data & attribution
 The aerial imagery layers are provided via York Region WMS services. This project uses those WMS layers to display imagery but is not maintained by York Region.
- The imagery is provided by York Region through AGS2 WMS and ArcGIS REST map services. This project uses those services but is not maintained or operated by York Region.
- The base map is provided by OpenStreetMap.
## Not affiliated
- HTML, CSS, JavaScript
- Leaflet (mapping library)
 York Region WMS layers (imagery source)
- York Region AGS2 WMS and ArcGIS REST map services (imagery sources)
- OpenStreetMap (base map)
## Troubleshooting & notes
 If imagery does not load for a selected year, check your network connection — the site fetches data from the York Region WMS servers.
- If imagery does not load for a selected year, check your network connection — the site fetches data from York Region's map services.
- If a layer crashes the browser on certain mobile devices, try a different browser or reduce browser memory usage.
## Contributing
 This is a small project maintained by one developer. If you'd like to contribute (fixes, improvements, accessibility tweaks), open an issue or a pull request.
- This is a small community project. If you'd like to contribute (fixes, improvements, accessibility tweaks), open an issue or a pull request.
## Credits
- Special thanks to [bryan7ran](https://github.com/bryan7ran) for [pull request #1](https://github.com/Vaughan-aerials/vaughan-aerials.github.io/pull/1), which updated the York Region WMS endpoint from `ww3.yorkmaps.ca` to `ags2.yorkmaps.ca` and restored the aerial imagery layers.
## License
Copyright © 2026 Vaughan Aerials. All rights reserved
## Contact
      <p>Repository: <a href="https://github.com/Vaughan-aerials/vaughan-aerials.github.io" target="_blank" rel="noopener">https://github.com/Vaughan-aerials/vaughan-aerials.github.io</a></p>
    </section>
