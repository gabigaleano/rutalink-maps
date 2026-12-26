# RutaLink maps

Offline data for RutaLink, one region per release. Currently: **Argentina**.

Each release holds the files the app downloads:

| File | What it is |
|---|---|
| `manifest.json` | What to download, with sizes and SHA-256 checksums |
| `argentina.pmtiles` | Vector map (OpenMapTiles schema, built with Planetiler) |
| `argentina-routing-<date>.tar` | Routing graph (built with Valhalla 3.9.2), with toll roads completed (the manifest names the current one) |
| `argentina-search-<date>.sqlite.gz` | Address and place search, plus speed limits and traffic cameras (the manifest names the current one) |

Speed limits come from OpenStreetMap tags or, where missing, are estimated from the road type. They can be wrong or out of date: the signs on the road always win.

Toll booths come from OpenStreetMap. Since 2026-12-26, the road around each booth is marked as a toll road, and stations that recently opened or closed are corrected by hand from the operators' notices and the press. Tolls change often in Argentina: some may be missing or out of date.

Red-light and speed cameras come from OpenStreetMap and, since 2026-12-21, from official lists: the City of Buenos Aires, the Province of Buenos Aires (provincial and national routes, not municipal streets) and the national road safety agency (national routes). Some are still missing, and many have no direction on record. In the City, video cameras count as red-light cameras only when they stand next to a signalised crossing.

## License and credits

- Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), from the [Geofabrik](https://download.geofabrik.de/) Argentina extract. These databases are derived from it and are available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- Map schema © [OpenMapTiles](https://openmaptiles.org/), [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Cameras in the City of Buenos Aires: Gobierno de la Ciudad de Buenos Aires, [Cámaras fijas de control vehicular](https://data.buenosaires.gob.ar/dataset/camaras-fijas-control-vehicular) and [Semáforos](https://data.buenosaires.gob.ar/dataset/semaforos), BA Data, [CC BY 2.5 AR](https://creativecommons.org/licenses/by/2.5/ar/).
- Cameras on routes of the Province of Buenos Aires: Ministerio de Transporte de la Provincia de Buenos Aires, [equipos de constatación](https://infraccionesba.gba.gob.ar/equiposDeConstatacion).
- Cameras on national routes: Agencia Nacional de Seguridad Vial, [radares autorizados](https://www.argentina.gob.ar/seguridadvial/radares-fijos-y-moviles-autorizados-para-operar-en-rutas-nacionales), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Provided as is, with no warranty.
