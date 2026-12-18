# Contributing to TerraGIS

## Opening the project

Open `terragis.qgz` in QGIS (3.22 LTR or newer; developed on 4.0.3). Don't open the files under `vector/` standalone unless you've read the CRS caveat below.

## Adding a new region: the ID rule

Countries are permanently fixed — no new countries will ever be added, so country ids (1–85) never need a collision-avoidance scheme.

Regions do get added over time, and because `vector/regions_polygons.geojson` / `vector/regions_data.geojson` are plain text, two people can edit them concurrently without git forcing a whole-file conflict. That's good for merging, but it means **git will silently merge two people's new regions even if they accidentally picked the same `id`** — there's no conflict, no warning, just a broken join afterwards (two regions answering to one id, or a region joining to the wrong data row). The fix is to never hand-guess the next free id:

> **New region id = 10000 + (parent country's existing id × 100) + n**, where `n` = 1, 2, 3… is the next unused suffix for that country.

Example: a new region in country id 34 → `13401`, `13402`, `13403`… A new region in country id 3 → `10301`, `10302`…

**Why the `+10000` offset:** existing legacy region ids run contiguously from 86–227. A naive `country_id × 100` scheme would put country 1's new regions at 100–199 and country 2's at 200–299 — both of which collide with that legacy range. Offsetting by 10000 puts every new id at 10100+, safely clear of it. Don't "simplify" this away — the offset is load-bearing, not decorative.

Set the same `id` value on the matching new row in `vector/regions_data.geojson` (via the layer join, or by hand) so the two stay linked.

## The projection only self-describes correctly inside the project

`vector/*.geojson` files have no embedded CRS of their own — GeoJSON's only CRS mechanism is a short name/URN, and "Terra Gall Stereographic" has no such portable identifier (it's a custom, non-Earth CRS with no EPSG code). The project file (`terragis.qgz`) carries an explicit per-layer CRS override that makes everything render correctly as long as you open it through the project.

**If you ever open a `vector/*.geojson` file standalone** — a script, another GIS tool, a fresh QGIS session without this project — it will have no CRS information and most tools will default to assuming WGS84. The coordinates are actually Terra Gall Stereographic meters (large values like `-2266671.7, -674157.3`, not longitude/latitude). Assign the CRS manually first using `projection/terra_gall_stereographic.wkt` or `.proj4` before trusting anything.

## General workflow

- `.geojson` merges cleanly at the feature level for *different* features, but not for the same feature edited twice, and not for a shared counter like the region id above. Pull before you start editing, commit and push promptly rather than holding edits open for a while.
- If two people need to edit the exact same feature at the same time, coordinate directly rather than relying on git to sort it out.
- Geometry (`*_polygons.geojson`) and attributes (`*_data.geojson`) are kept in separate files on purpose — a pure attribute edit (renaming something, updating a stat) shouldn't require resaving the much heavier geometry file.
