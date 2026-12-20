# RutaLink maps

Offline data for RutaLink, one region per release. Currently: **Argentina**.

Each release holds the files the app downloads:

| File | What it is |
|---|---|
| `manifest.json` | What to download, with sizes and SHA-256 checksums |
| `argentina.pmtiles` | Vector map (OpenMapTiles schema, built with Planetiler) |
| `valhalla_tiles.tar` | Routing graph (built with Valhalla 3.5.1) |
| `argentina-search.sqlite.gz` | Address and place search, plus speed limits and traffic cameras |

Speed limits come from OpenStreetMap tags or, where missing, are estimated from the road type. They can be wrong or out of date: the signs on the road always win.

Red-light and speed cameras come from OpenStreetMap too. Some are missing, and about half have no exact direction on record.

## License and credits

- Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), from the [Geofabrik](https://download.geofabrik.de/) Argentina extract. These databases are derived from it and are available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- Map schema © [OpenMapTiles](https://openmaptiles.org/), [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Provided as is, with no warranty.
