# TerraGIS

Cartographic source data for Terra, the fictional world used by the Particracy worldbuilding/game setting. This repo contains the QGIS project, the editable vector sources (country/region/continent borders and their attribute data), the georeferenced raster backgrounds used to draw them, and the custom map projection the whole project is built on.

This is a **private repository**. Access is by invitation; licensing terms are not yet finalized (the underlying work is partly shared with the developer of [ptr.zanz2.dev](https://ptr.zanz2.dev), the game that consumes this map data).

## Requirements

QGIS 3.22 LTR or newer. Developed and tested on QGIS 4.0.3.

## Opening the project

Clone the repo and open `terragis.qgz` in QGIS. Everything — the custom projection and the layer joins — is embedded in the project file and will load correctly without any extra setup.

## Repository structure

- `terragis.qgz` — the QGIS project.
- `vector/` — editable vector sources: `continents.geojson`, `terra.geojson`, and the countries/regions pairs (`countries_polygons.geojson` + `countries_data.geojson`, `regions_polygons.geojson` + `regions_data.geojson`), geometry and attributes kept separate and joined by `id` inside the project, same pattern as before, just in plain-text GeoJSON instead of GeoPackage so concurrent edits merge instead of forcing a whole-file conflict. See `CONTRIBUTING.md` before adding new regions.
- `geojsons/` — **generated exports** (`terra.geojson`, `terratest.geojson`), the merged countries+regions data consumed by the Particracy game. Not hand-edited.
- `georeferences/` — georeferenced raster backgrounds used as tracing references, plus the hand-digitized line/polygon work built from them. The large rasters themselves (`*.tif`) aren't in git — see "Large files" below.
- `export/` — rendered map outputs.
- `projection/` — the custom CRS in portable, non-QGIS-specific forms (see below).

## Using the Terra Gall Stereographic projection

The whole project uses a custom coordinate reference system, "Terra Gall Stereographic" — a Gall Stereographic projection on a fictional spherical "Terra" datum (not Earth). Three ways to use it:

1. **Inside this project** — just open `terragis.qgz`. Every layer's CRS is embedded as full WKT, so it loads correctly automatically.
2. **In your own QGIS profile** — Settings → Custom Projections → Import → select `projection/terra_gall_stereographic_custom_crs.xml`. Lets you create new layers in this CRS without opening this project first.
3. **In any other GIS tool or script** — use `projection/terra_gall_stereographic.wkt` or `projection/terra_gall_stereographic.proj4` directly.

**Caveat:** the files under `vector/` have no CRS information of their own (GeoJSON can't portably embed a custom, non-EPSG CRS) — they only render correctly when opened through `terragis.qgz`, which carries the authoritative CRS override per layer. If you open one of those files standalone, assign the CRS manually first using the files in `projection/`, or the coordinates (raw Terra-meters) will be misinterpreted as WGS84 longitude/latitude. See `CONTRIBUTING.md` for details.

## Large files

`georeferences/*.tif` (georeferenced raster backgrounds, including an ~1.8GB full-resolution raster) are not committed to git — they're published as assets on a GitHub Release instead. [Link added once the first release is published.]

## Contributing

See `CONTRIBUTING.md` for the region-id convention (important — prevents silent data corruption when multiple people add new regions concurrently) and the general editing workflow.
