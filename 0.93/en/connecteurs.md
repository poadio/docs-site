# Connectors

> A connector is a ready-to-use flow step: an HTTP request, a SQL query, the analysis of a file. Each one runs in its own container and has its own page in this documentation, taken from the engine’s catalog.

*The flow hands its parameters and its credential to the container. The container returns a result, which the following steps read.*

- Connector step — http-request@1.0.0
- Parameters — values and expressions
- Credential — handed over at run time
- Container — pinned image version
- Result — read by the following steps

## The engine’s catalog

6 connectors in the engine’s catalog. Each one has its own page: its parameters, the credential it expects, what it returns, and a step ready to copy.

### Code

- [Docker image](https://docs.poad.io/0.93/en/connecteurs/custom-image/) `custom-image@1.0.0` — Runs any Docker image as a flow step.

### Internet

- [HTTP request](https://docs.poad.io/0.93/en/connecteurs/http-request/) `http-request@1.2.0` — Calls an HTTP or HTTPS address and returns the status code, headers and body of the response.

### Databases

- [PostgreSQL](https://docs.poad.io/0.93/en/connecteurs/postgres/) `postgres@1.0.0` — Runs a SQL query on a PostgreSQL database and returns the rows as JSON.

### Files

- [Read a source](https://docs.poad.io/0.93/en/connecteurs/source-read/) `source-read@1.3.3` — Reads a JSON, GeoJSON, CSV, JSONL, ICS (calendar), XLSX, ODS (spreadsheets), XML (RSS, Atom…), KML, KMZ or GPX source (a file from a previous step, an uploaded file or an http(s) address, gzip recognized), keeps the declared columns, converts their values, then writes the rows to rows.jsonl or streams them into the database (load). In sample mode, returns the first rows and their fields, without writing anything.

### Video

- [Media information](https://docs.poad.io/0.93/en/connecteurs/mediainfo/) `mediainfo@0.1.0` — Reads the duration, codec and dimensions of an audio or video file. Temporary: mediainfo is installed at startup (apk) for lack of a dedicated pinned image.

### Geography

- [GDAL (geographic data)](https://docs.poad.io/0.93/en/connecteurs/gdal/) `gdal@1.2.0` — Converts, reprojects and describes geographic data with GDAL: vector to a file (GeoPackage, GeoJSON, zipped Shapefile, FlatGeobuf, CSV, KML) or to a PostGIS table of the project (named layer, several layers in the same GeoPackage step after step), raster to GeoTIFF or COG, and a description (layers, fields, SRS, extent) returned in the step’s output.

## A connector step

In the flow editor, connectors are sorted by group in the palette on the left: you drag one onto the graph, then configure it in its panel. In the flow file, it’s a step of type `connector`.

```json
{
  "id": "appel",
  "name": "appel",
  "type": "connector",
  "connector": "http-request@1.0.0",
  "params": {
    "url": "{{ vars.API_URL }}/dossiers/{{ input.dossier }}",
    "method": "GET"
  }
}
```

| Key | Role |
| --- | --- |
| `connector` | The connector and its version: `<identifiant>@<version>`. |
| `params` | Its parameters. Each connector’s page lists them. |
| `connection` | The name of a connection (External services screen), for a connector that calls out through the engine’s egress (“HTTP request” 1.2.0 and later). |
| `credential` | The name of a connection of the type the connector expects (former key, still accepted). |
| `retry` | New attempts after a failure: `count` (0 to 5), `delaySeconds`, `backoff` (`fixed` or `exponential`). |
| `timeoutSeconds` | Maximum duration of the step. It overrides the connector’s own. |
| `onError` | `stop` stops the flow on a failure, `continue` moves on. |
| `when` | `failed`: the step only starts if an upstream step failed (even after a stop); `always`: in both cases. Absent: when everything goes well. |
| `store` | Writes a file produced by the step to the project’s Storage, when the step ends: `{ "file", "object": "<bucket>/<chemin>", "contentType", "upsert" }`, or a list. |
| `timeoutSeconds` | On a `function` step, the gateway waits this long for the function, 900 s at most (15 min); a public call keeps its usual timeout. |

## Writing to Storage

A connector or function step declares where the files it produces go (`/files/out` of a container, `putFile` of a function) with `store`. When the step ends, poad writes each file to the named bucket, with the service key: neither the step nor the engine’s egress touches it.

```json
{
  "id": "convertir",
  "name": "convertir",
  "type": "connector",
  "connector": "gdal@1.2.0",
  "params": { "operation": "convert", "object": "depots/{{ trigger.record.name }}", "format": "gpkg", "output": "livrable" },
  "store": {
    "file": "livrable.gpkg",
    "object": "livrables/{{ trigger.record.name }}.gpkg",
    "contentType": "application/geopackage+sqlite3",
    "upsert": true
  }
}
```

- The bucket is written as is, as for reading (`object` in source-read and gdal): it’s the permission given to the step. poad’s internal buckets are refused.
- The path can be computed from the trigger, the inputs, upstream steps or the step itself (`{{ steps.convertir.file }}`). It is checked at run time: no “..”, no empty segment.
- `file` can be omitted when the step produced only one file. Without `upsert: true`, an object that already exists makes the step fail.
- The step’s output gets `stored`: `[{ file, object, size }]`. Each write leaves a line in `poad logs flows`.
- A flow that watches a bucket (“File upload” trigger) can’t write under the prefix it watches: it would restart endlessly. Write elsewhere or narrow the prefix. Two flows that restart each other are still possible: the trigger’s rate limit (120 per minute by default) slows them down.

## On failure

A step with `"when": "failed"` starts when an upstream step failed, even if that failure stops the flow: it can notify someone or write a status. The flow stays failed.

```json
{
  "id": "alerte",
  "name": "alerte",
  "type": "email",
  "when": "failed",
  "params": {
    "to": "equipe@exemple.fr",
    "subject": "Flow {{ execution.flow }} failed",
    "text": "{{ execution.error.step }}: {{ execution.error.message }} ({{ execution.error.code }})"
  }
}
```

| Expression | Value |
| --- | --- |
| `{{ steps.convertir.error.message }}` | The message of the failed step, as it appears in the run. |
| `{{ steps.convertir.error.code }}` | `timeout`, `exit_code` (with `exit_code`), `http_error` (with `status`), `store_failed`, `unresolved_reference`, `cancelled`, `step_failed`… |
| `{{ execution.error }}` | The first failed step of the run: `{ step, message, code }`. |

## Reading the result

A step returns an object. The steps placed after it read it by its name: `{{ steps.appel.status }}`. Each connector’s page lists the keys it returns.

- What the container writes to its output is not its result: these are its logs, visible in the Logs screen and on the step of a run.
- When the step fails, its “On failure” setting decides whether the flow stops or continues.

## Versions and images

A step always refers to a precise version of the connector, and each version pins the version of its Docker image: a flow gives the same result tomorrow as today.

The catalog ships with the engine. After an upgrade (`poad upgrade`), the connectors it brings appear in the editor’s palette and in this documentation, with no other setting.

> **No connector does what you need?**
> The “Docker image” connector runs the image of your choice as a flow step, and a “Function” step calls a function of your project.

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
