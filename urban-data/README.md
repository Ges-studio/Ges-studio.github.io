# GES Urban Intelligence Database — Tehran pilot

Version 0.1.0 · catalog updated 2027-01-01.

This public starter catalog is not a production valuation service or a statutory planning register. It registers 86 candidate layers across 12 categories; **one spatial layer** is presently imported (22 preliminary district polygons). Acquisition labels do not imply verified complete coverage.

## Files
- `catalog.json`: versioned machine-readable layer/source/category registry. Edit this first for catalog updates.
- `datasets/GES_Tehran_Starter.gpkg`: GeoPackage with one feature layer and four attribute tables (catalog layers, sources, categories, metadata).
- `datasets/tehran-districts-osm.geojson`: equivalent district feature collection, WGS 84 (EPSG:4326).
- Target projected analysis CRS for Tehran: EPSG:32639; reproject when calculating metric areas/distances.

## Updating
1. Acquire each permissible dataset and retain original source URL, acquisition date, source version, original CRS, license and geographic extent.
2. Check coverage, CRS, geometry, topology, attributes, accuracy, official status, and publication rights. Record results separately from raw inputs.
3. Preserve stable IDs in catalog.json. Add file paths and actual record_count only after importing. Use stages imported / available / verify / request / derived exactly. Update version, updated_at, and source_date when known. Keep JSON and GeoPackage metadata synchronized; rebuild starter database when tables change.
4. Keep restricted or client-owned data and identifiable property or personal records outside this public repository. Publish only authorized, suitably aggregated data or open data under its license.
5. Maintain provenance and upstream attribution on any derived layer. Analyze with explicit known data gaps; do not use preliminary boundaries as legal zoning or property boundaries.

## Initial data and licence
The 22 OSM administrative polygons were filtered by the explicit Tehran district name and normalized district identifier. Numbering 1–22 and ring closure checked; accuracy, currency and topology against official boundaries have not been verified.

© OpenStreetMap contributors — [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) ([OSM attribution](https://www.openstreetmap.org/copyright)). Derived GeoJSON and the district feature table are distributed under ODbL 1.0. Original extract: [Hoseinnematolahi/Iran-district-municipality-Geo-Json](https://github.com/Hoseinnematolahi/Iran-district-municipality-Geo-Json/blob/main/Iran-district-municipality_V01.geojson), blob f22b5033e04f606c920bf9921f08aac5f0718af6; source capture date unknown. GES only filtered and normalized the 22 features. The catalog's independently authored registry is separate from OSM geometries.
