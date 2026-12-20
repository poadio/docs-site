# Read a source

> Reads a JSON, GeoJSON, CSV, JSONL, ICS (calendar), XLSX, ODS (spreadsheets), XML (RSS, Atom…), KML, KMZ or GPX source (file from a previous step, uploaded file or http(s) address, gzip detected), keeps the declared columns, converts their values, then writes the rows to rows.jsonl or streams them into the database (load). In sample mode, returns the first rows and their fields, without writing anything.

*The flow hands the parameters and the credential to the container; the step returns its result to the following ones.*

- Flow step — source-read@1.3.3
- Credential — PostgreSQL
- Container — python:3.14.10-alpine3.24
- Result — rows, file, loaded…

## In a flow

In the flow editor, the “Read a source” step is in the “Files” group: drag it onto the graph, then configure it in its panel. In the flow file, it is a step of type `connector`, which names the connector and its version: `source-read@1.3.3`.

```json
{
  "id": "source-read",
  "name": "source-read",
  "type": "connector",
  "connector": "source-read@1.3.3",
  "params": {
    "format": "json"
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `input` | text | no | — | File to read. Path of the file under /files/in: name of the step that produced it, then file name. A single origin: input, object or url. |
| `object` | text | no | — | Storage object. Object in the project’s Storage: <bucket>/<path>. The bucket is written as is (it is the permission given to the step); the path can be computed, for example depots/{{ trigger.record.name }} in a flow started by an upload. poad-sources/<path> for a file uploaded in the sources. Streamed by the step from poad, with its token. A single origin: input, object or url. |
| `url` | text | no | — | Address. http(s) address streamed, without a secret (a secret goes through an http-request step and its credential, then input). |
| `headers` | code (json) | no | — | Headers. HTTP headers without a secret for url: { "Accept": "text/csv" }. |
| `format` | choice: `json` (JSON), `geojson` (GeoJSON), `csv` (CSV), `jsonl` (JSONL (one JSON line per row)), `ics` (ICS (iCalendar calendar)), `xlsx` (XLSX (Excel spreadsheet)), `ods` (ODS (OpenDocument spreadsheet)), `xml` (XML (RSS, Atom…)), `kml` (KML), `kmz` (KMZ (compressed KML)), `gpx` (GPX (GPS tracks)) | yes | — | Format. |
| `columns` | code (json) | no | — | Columns. Object { "column": { "from": "path", "transform": "…" } }. from: path in a row (name, a.b, coordinates[0]); in GeoJSON, “name” means properties.name and “geometry” the geometry; in CSV, the name of the header column, or its position "#1" (first column) when its header is empty or duplicated. Without from: the column name. transform: text, trim, number, integer, boolean, date, geojson or json. Required, except in sample mode. Fields of a row per format: see the help of the options parameter. |
| `root` | text | no | — | Row array. Path of the row array in the document (data.items). Default: the root if it is an array; features for GeoJSON. Only used if `format` is `json` or `geojson`. |
| `csv` | code (json) | no | — | CSV options. { "delimiter": ",", "header": true, "encoding": "utf-8" }. Without delimiter: “,”, or “;” / tab / “\|” if the first line has no comma. Only used if `format` is `csv`. |
| `options` | code (json) | no | — | Format options. Reader options, depending on the format. xlsx / ods: { "sheet": "Feuil1" or 2, "header": 3 or false } (sheet by name or position, header row; by default the first visible sheet and the first row with at least two cells). ics: { "expand": { "until": "2027-12-31", "from": "2026-01-01", "max": 5000 } } expands recurrences (RRULE, EXDATE, RECURRENCE-ID) over the window; without expand, one row per VEVENT, rule in rrule. xml: { "records": "channel/item", "namespaces": { "a": "http://www.w3.org/2005/Atom" } } (path of the records, attributes as @name; RSS and Atom detected automatically). gpx: { "kinds": ["wpt", "rte", "trk"] }. kml / kmz: no options (one row per Placemark, geometry as GeoJSON). Only used if `format` is `ics`, `xlsx`, `ods`, `xml` or `gpx`. |
| `load` | text | no | — | Load into the database. Run identifier ({{ execution.id }}): the rows are streamed into _poad.source_rows (COPY, one transaction) instead of rows.jsonl. Requires the project-db credential. |
| `sample` | text | no | — | Sample. Number of rows (1 to 1000): sample mode, limited in size (512 KiB) and duration (30 s). Returns { sample: { format, rows, fields, complete, details, options } } as output, with no file and no load; columns becomes optional and load is ignored. |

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

> **The secret does not leave the engine**
> The flow file contains only the name of the credential. Its values are handed to the container at run time; they appear neither in an expression nor in the logs.

## What the step returns

| Key | Type | Description |
| --- | --- | --- |
| `rows` | number | Number of rows read and written (or loaded). |
| `file` | text | Without load: name of the file written, rows.jsonl, one JSON line per row, with only the declared columns. |
| `loaded` | boolean | With load: true, the rows are in _poad.source_rows (run_id = load). |
| `problems` | object | { count, examples }: values not converted (kept as null); at most 20 examples, { row, column, value, message }. |
| `sample` | object | In sample mode: { format, rows, fields, complete, details, options }; options: those to write in the declaration (sheet, header, path found). |

A step placed after it reads a key by the step’s name: `{{ steps.source-read.rows }}`.

It can also write files. You can view and download them in the Flows screen, on the step of a run.

## Run

| Setting | Value |
| --- | --- |
| Reference | `source-read@1.3.3` |
| Image | `python:3.14.10-alpine3.24` |
| Resources | 1 core, 512Mi of memory |
| Maximum duration | 3600 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | etl, source, json, geojson, csv, jsonl, ics, xlsx, ods, xml, rss, kml, gpx, import, transformation |

The step runs alone, in a fresh container. What the container writes to its output reaches the project logs, with the name of the flow, of the run and of the step.

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
