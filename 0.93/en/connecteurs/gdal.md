# GDAL (geographic data)

> Converts, reprojects and describes geographic data with GDAL: vector to a file (GeoPackage, GeoJSON, zipped Shapefile, FlatGeobuf, CSV, KML) or to a PostGIS table of the project (named layer, several layers in the same GeoPackage step after step), raster to GeoTIFF or COG, and a description (layers, fields, SRS, extent) returned in the step’s output.

*The flow hands the parameters and the credential to the container; the step returns its result to the following ones.*

- Flow step — gdal@1.2.0
- Credential — PostgreSQL
- Container — ghcr.io/osgeo/gdal:ubuntu-small-3.13.3
- Result — operation, file, table…

## In a flow

In the flow editor, the “GDAL (geographic data)” step is in the “Geography” group: drag it onto the graph, then configure it in its panel. In the flow file, it’s a step of type `connector`, which names the connector and its version: `gdal@1.2.0`.

```json
{
  "id": "gdal",
  "name": "gdal",
  "type": "connector",
  "connector": "gdal@1.2.0",
  "params": {
    "operation": "convert",
    "destination": "file",
    "format": "gpkg",
    "layer_mode": "create",
    "geometry_type": "auto",
    "make_valid": false,
    "explode_collections": false,
    "encoding": "auto",
    "max_input_mb": 512,
    "max_seconds": 1800
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `operation` | choice: `convert` (Convert a vector (ogr2ogr)), `raster` (Convert a raster (gdalwarp, gdal_translate)), `info` (Describe a source (ogrinfo, gdalinfo)) | yes | `"convert"` | Operation. |
| `input` | text | no | — | File to read. File from a previous step: <step>/<file> under /files/in. A ZIP archive (zipped Shapefile…) is read in place, and so is a gzip file. A single source: input, object, url or source_table. |
| `object` | text | no | — | Storage object. Object in the project’s Storage: <bucket>/<path>. The bucket is written as is (it’s the permission given to the step); the path can be computed, for example depots/{{ trigger.record.name }}. poad-sources/<path> for a file uploaded to the sources. Read by the step from poad (GET …/object, the step’s token), never through the egress. A single source: input, object, url or source_table. |
| `url` | text | no | — | Address. Public http(s) address, downloaded by the step (never by GDAL) through the engine’s egress (poad-egress, log: poad logs egress step=<step>): private network, localhost, the engine and poad projects are refused, and each redirect is checked again. No secrets: a protected source goes through an http-request step and its credential, then input. |
| `source_table` | text | no | — | Source table. Table of the project’s database to read (schema.table), to export it to a file or describe it. Requires the project-db credential. Only used if `operation` is `convert` or `info`. |
| `inner_path` | text | no | — | File in the archive. Path of the dataset in a ZIP archive, if there are several (COMMUNE/COMMUNE.shp). Without it, the archive’s only dataset. |
| `layer` | text | no | — | Layer. Layer of the source (GeoPackage with several layers…). Without it: all layers (convert to a format that holds several, info) or the only layer. Only used if `operation` is `convert` or `info`. |
| `destination` | choice: `file` (Step file), `table` (PostGIS table of the project) | no | `"file"` | Destination. Only used if `operation` is `convert`. |
| `format` | choice: `gpkg` (GeoPackage (.gpkg)), `geojson` (GeoJSON (.geojson)), `shp_zip` (Zipped Shapefile (.shp.zip)), `fgb` (FlatGeobuf (.fgb)), `csv` (CSV, geometry as WKT (.csv)), `kml` (KML (.kml)) | no | `"gpkg"` | File format. GeoJSON, FlatGeobuf and CSV hold a single layer. GeoParquet is not offered: the Parquet driver is not in the GDAL ubuntu-small image. Only used if `operation` is `convert` and `destination` is `file`. |
| `raster_format` | choice: `cog` (COG, cloud-optimized GeoTIFF (.tif)), `gtiff` (Tiled GeoTIFF (.tif)) | no | `"cog"` | Raster format. Only used if `operation` is `raster`. |
| `output` | text | no | — | Name of the produced file. Letters, digits, “.”, “_” and “-”; the format’s extension is added if missing. Default: the name of the source. A step file is 64 MiB at most. |
| `layer_name` | text | no | — | Name of the written layer. Name of the layer in the produced file (ogr2ogr -nln), 63 characters at most. Without it: the name of the source layer. A single source layer (set “layer” if it has several). Only used if `operation` is `convert` and `destination` is `file`. |
| `append_to` | text | no | — | Add to the GeoPackage. GeoPackage from a previous step (<step>/<file> under /files/in): the layer is added to a copy of that file (ogr2ogr -update), returned under the same name (or “output”). Chain several gdal steps for a single file with several layers. gpkg format only. Only used if `operation` is `convert` and `destination` is `file`. |
| `layer_mode` | choice: `create` (Fail (create)), `overwrite` (Replace it (overwrite)), `append` (Add the features (append)) | no | `"create"` | If the layer already exists. With “append_to”: what to do if the GeoPackage already has a layer with this name. Only used if `operation` is `convert` and `destination` is `file`. |
| `table` | text | no | — | Destination table. schema.table in lowercase (public.communes; without a schema: public). poad’s system schemas are refused. Requires the project-db credential and PostGIS in the database. Only used if `operation` is `convert` and `destination` is `table`. |
| `mode` | choice: `create` (Fail (create)), `overwrite` (Replace it (overwrite)), `append` (Add the rows (append)) | no | `"create"` | If the table exists. Loading happens in a single transaction: on failure, nothing is written. Only used if `operation` is `convert` and `destination` is `table`. |
| `geometry_column` | text | no | `"geom"` | Geometry column. Name of the geometry column of a created table (geom). Only used if `operation` is `convert` and `destination` is `table`. |
| `where` | text | no | — | Filter. Attribute filter: columns, numbers, 'texts', comparisons, AND, OR, NOT, IN, IS NULL, LIKE, BETWEEN, parentheses. No function, no subquery, no semicolon. Only used if `operation` is `convert`. |
| `select` | text | no | — | Kept columns. Column names separated by commas; the geometry is always kept. Without it: all of them. Only used if `operation` is `convert`. |
| `s_srs` | text | no | — | Source SRS. Only give it if the source doesn’t declare one (Shapefile without .prj): authority:code, EPSG:2154. Only used if `operation` is `convert` or `raster`. |
| `t_srs` | text | no | — | Reproject to. Target SRS, authority:code: EPSG:4326 (WGS 84), EPSG:2154 (Lambert 93), EPSG:3857. No WKT, no PROJ string. Only used if `operation` is `convert` or `raster`. |
| `geometry_type` | choice: `auto` (Automatic (multi for PostGIS for lines and polygons)), `keep` (The source’s), `POINT` (Point), `MULTIPOINT` (MultiPoint), `LINESTRING` (LineString), `MULTILINESTRING` (MultiLineString), `POLYGON` (Polygon), `MULTIPOLYGON` (MultiPolygon), `GEOMETRY` (Any geometry), `PROMOTE_TO_MULTI` (Promote to multi), `CONVERT_TO_LINEAR` (Curves converted to lines) | no | `"auto"` | Geometry type. Only used if `operation` is `convert`. |
| `make_valid` | boolean | no | `false` | Make geometries valid. Only used if `operation` is `convert`. |
| `explode_collections` | boolean | no | `false` | Explode collections. One feature per part of a multi-geometry. Only used if `operation` is `convert`. |
| `encoding` | choice: `auto`, `UTF-8`, `CP1252`, `ISO-8859-1`, `ISO-8859-15` | no | `"auto"` | Encoding of a Shapefile. auto: the one in the .cpg file, otherwise the one GDAL guesses. Written files are in UTF-8. Only used if `operation` is `convert`. |
| `bbox` | text | no | — | Extent. xmin,ymin,xmax,ymax: convert keeps the features that touch it; raster crops the image. In the source’s SRS, or in bbox_srs. Only used if `operation` is `convert` or `raster`. |
| `bbox_srs` | text | no | — | SRS of the extent. Only used if `operation` is `convert` or `raster`. |
| `resolution` | text | no | — | Resolution. Size of a pixel in the target SRS: 10 (square) or 10,20 (x,y). Only used if `operation` is `raster`. |
| `resampling` | choice: `near`, `bilinear`, `cubic`, `cubicspline`, `lanczos`, `average`, `mode`, `min`, `max`, `med`, `q1`, `q3` | no | `"near"` | Resampling. near for classes (land cover), bilinear or cubic for continuous values (elevation). Only used if `operation` is `raster`. |
| `compression` | choice: `deflate`, `lzw`, `zstd`, `none` | no | `"deflate"` | Compression. Only used if `operation` is `raster`. |
| `info_kind` | choice: `auto` (Automatic (vector, otherwise raster)), `vector` (Vector), `raster` (Raster) | no | `"auto"` | Kind of source. Only used if `operation` is `info`. |
| `max_input_mb` | number, from 1 to 4096 | no | `512` | Maximum source size (MiB). Beyond it, the download stops and the step fails. The step’s working disk must also hold the source and the result. |
| `max_seconds` | number, from 10 to 3600 | no | `1800` | Maximum duration (s). Download and GDAL included: beyond it, GDAL is stopped, temporary files are removed and the step fails. |

Parameters go in `params`. A value can contain an expression, replaced at run time: `{{ input.dossier }}`, `{{ vars.API_URL }}`. A missing optional parameter takes its default value, if it has one.

## Credential

This step can use a credential of type `postgres` (PostgreSQL), optional. Create it in the External services screen (a connection of this type), then give its name to the step: `"credential": "mon-postgres"`.

Connection to a PostgreSQL database.

| Field | Type | Required | Role |
| --- | --- | --- | --- |
| `host` | text | yes | Host. |
| `port` | number | yes | Port. |
| `database` | text | yes | Database. |
| `user` | text | yes | User. |
| `password` | secret | yes | Password. |
| `sslmode` | text | no | SSL mode. disable, allow, prefer, require, verify-ca or verify-full. |

> **The secret never leaves the engine**
> The flow file only contains the credential’s name. Its values are handed to the container at run time; they appear neither in an expression nor in the logs.

## What the step returns

| Key | Type | Description |
| --- | --- | --- |
| `operation` | text | convert, raster or info. |
| `file` | text | Name of the produced step file (convert to a file, raster); the following steps read it under /files/in/<step>/<file>. |
| `table` | text | convert to a table: the schema.table written. |
| `features` | number | Number of features written (convert: in the file, all layers included, or the table, after the operation) or read (info). |
| `epsg` | number | EPSG code of the result (first layer); null if the SRS has no EPSG code. |
| `extent` | list | Extent of the result [xmin, ymin, xmax, ymax], in its SRS. |
| `layers` | list | convert: layers of the result (with append_to, all those of the produced GeoPackage), { name, features, geometry_type, epsg, srs, extent, fields: [{ name, type }] }. |
| `info` | object | info: { kind: vector, driver, layer_count, layers: [{ name, features, geometry_type, geometry_column, epsg, srs, extent, fields }] } or { kind: raster, driver, width, height, band_count, bands, epsg, srs, resolution, extent, compression }. |
| `raster` | object | raster: description of the produced file (same keys as info for a raster). |
| `source` | object | Source read: { label (file, address without parameters, or table), layer, layers }. |
| `destination` | object | { kind: file, file, format, driver, size } or { kind: table, schema, table, mode, geometry_column }. |
| `options` | object | Options applied (where, select, s_srs, t_srs, bbox, resolution…). |
| `warnings` | object | GDAL warnings: { count, examples } (20 examples at most); each line is also in the step’s log. |
| `duration_s` | number | Duration of the step, in seconds. |

A step placed after it reads a key by the step’s name: `{{ steps.gdal.operation }}`.

It can also drop files. You can see and download them in the Flows screen, on the step of a run.

## Run

| Setting | Value |
| --- | --- |
| Reference | `gdal@1.2.0` |
| Image | `ghcr.io/osgeo/gdal:ubuntu-small-3.13.3@sha256:64250faf833c06d4b21afce4c27190039ba7ab58d70f0eebc87cf77d929c0b40` |
| Resources | 1 core, 2Gi of memory |
| Timeout | 3600 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | gdal, ogr2ogr, gis, postgis, shapefile, geopackage, geojson, flatgeobuf, geotiff, cog, reprojection, lambert 93, import, export |

The step runs on its own, in a fresh container. What the container writes to its output ends up in the project’s logs, with the name of the flow, the run and the step.

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
