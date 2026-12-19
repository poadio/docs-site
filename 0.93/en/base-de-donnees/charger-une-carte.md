# Load a map

> The points of the visible extent, or their clusters computed by the database beyond 2,000 points: a readable map with 100,000 rows, under the RLS rules.

A map never reads the store page: it asks the database for the points of the **visible extent**, over the whole filtered result of the store, under the user’s role (the RLS rules apply). As long as there are at most 2,000 points in the extent, or from zoom 16, the database returns the points; beyond, it groups them into **clusters** on a grid, with their count and, if you ask for it, a measure (the average of a delay, for example): that is the heat map.

## In the designer

A map bound to a store has a **Loading** section in its binding:

- **Points**: *Automatic* (the whole filtered result if it fits under the cap, otherwise the visible extent), *Visible extent* (always), *All* (up to the cap; beyond it, the map says “5,000 of 12,400”).
- **Cap**: 5,000 points at most.
- **Clusters**: *Server* (beyond 2,000 points in the extent, below zoom 16, the database returns counted bubbles), *Browser* (the points, grouped by the map) or *None*.
- **Cluster colour** (server clusters): the number of points, or the average, sum, minimum or maximum of a numeric column; bubbles go from green to red.

Clicking a bubble zooms the map to its points. Each end of movement reads the extent again (after 250 ms of calm); the store does not move: its page, filters and current row stay the same. A store filter does reload the map.

## Several layers

The binding of the map is its first layer. **Layers**, in the inspector, adds more: one card per layer, with its store, name, colour, line, icon, tooltip, and the **Hidden** and **Bubbles** switches. “+ Layer” adds one; dragging changes the order. The layer at the top of the list is drawn on top, as in the legend.

- `color=#c70d52`: a fixed colour; `by=status` and `values=open:#1a7f37,closed`: one colour per value, in the given order.
- `line=dash` (or `dot`, `double`), `width=3`, `radius=6`, `opacity=0.6`.
- `icon=train`: a library icon on each point; `icon=svg:public/station.svg`: an SVG image of the project; `icons=freight:train,school:school`: one icon per value. The legend shows each icon.
- `cluster`: the points of this layer are grouped into bubbles, in the layer colour.
- `tooltip=name` or `tooltip={{ row.name }} ({{ row.travellers }})`: the tooltip on hover.
- `hidden`: unchecked at start, read only when checked; `minzoom=8`, `maxzoom=14`.
- 200 characters per layer, 40 layers at most. A layer that is too long is flagged in its card and not saved.

The **Text** mode shows the same thing as lines: `store|Name|key=value|…`. The application file and the MCP keep this format.

With many objects, only points are grouped into bubbles: lines and polygons always arrive, up to 5,000. A layer bound to an SQL function is read whole through `/rpc/<function>/geo`, with its arguments; it is read again when they change.

## Lines and polygons at the zoom

For a geometry column, the map always sends its zoom (whole level), even in *All* mode. The database then simplifies each line and each polygon to the pixel (`ST_SimplifyPreserveTopology`, tolerance of 360 / (256 · 2zoom) degrees) and rounds its coordinates to that pixel: 3 decimals at zoom 5, 4 at zoom 10, 6 from zoom 15. On screen, nothing changes; the response is much lighter. At each change of level (after 250 ms of calm), the layer is read again at that level. Points do not move.

A response stays limited to 2 MB. A layer read whole and refused (`geo_too_large`) is read again at the map zoom, then on the visible extent. If nothing gets through, the legend marks it in error: a red “!” instead of its symbol, and “Layer too heavy: zoom in or filter” as a tooltip. The `app_map_load_error` line goes to the log sink (with the `request_id` of the refused read) and, from engine 0.93.155, counts in the display errors of the application Home.

## Drawing on the map

**Drawing** (point, line, polygon, rectangle, selection) puts a toolbar on the map. The “Drawing” event gives `event.geometry` (the last shape, as GeoJSON), `event.feature` and `event.features`. A click gives `event.lng`, `event.lat` and, on an object, `event.key` and `event.properties`.

## In an application definition

Loading is written in the map’s binding, `data.load`. Without `data.load`, the map loads in `auto`, cap 5,000, server clusters. `load` only exists on a map (`load_not_supported` elsewhere).

```json
{
  "type": "map",
  "name": "carteGares",
  "data": {
    "store": "gares",
    "fields": { "geometry": "geom" },
    "load": {
      "mode": "auto",
      "cap": 5000,
      "cluster": "server",
      "measure": { "fn": "avg", "field": "retard_min" }
    }
  }
}
```

`select` (64 columns at most) adds columns to each point, on top of the binding’s `fields` (a tooltip, a colour by column).

## With @poadio/data

```ts
const { data, error } = await poad.from('gares').geo({
  where: { region: 'Auvergne-Rhône-Alpes' },
  geometry: 'geom',                 // or latitude: 'lat', longitude: 'lon'
  bbox: [-1.2, 44.8, 6.3, 48.9],    // visible extent [west, south, east, north]
  zoom: 7,
  select: ['nom', 'retard_min'],
  cluster: { cell: 60, measure: { fn: 'avg', field: 'retard_min' } },
});
```

The response states its `mode`: points (`features`) or clusters (`clusters`). `in_bbox` counts the points of the extent; each cluster gives its center, its number of points, its measure (`value`) and the extent of its points (a click zooms on it). For a column of lines or polygons, `shapes` counts them (`in_bbox`, `returned`, `cap`, `truncated`) and gives, with a zoom, the `tolerance` of their simplification, in degrees.

```json
{ "mode": "features", "in_bbox": 812, "truncated": false,
  "features": [{ "key": 12, "lng": 4.86, "lat": 45.76, "row": { "nom": "Lyon Part-Dieu", "retard_min": 4.2 } }] }

{ "mode": "clusters", "in_bbox": 48210, "cells": 312, "truncated": false,
  "clusters": [{ "lng": 4.9, "lat": 45.7, "count": 120, "value": 1.3, "bbox": [4.6, 45.5, 5.1, 45.9] }] }
```

## The request

| Key | Role |
| --- | --- |
| `geometry` | A PostGIS `geometry` or `geography` column, in any SRID. A line or a polygon also returns its shape (`geometry`, GeoJSON simplified to the zoom) and a point on its surface. |
| `latitude`, `longitude` | Instead of `geometry`: two numeric columns. |
| `bbox`, `zoom` | The visible extent in degrees and the map zoom (0 to 24). Without `bbox`: the whole filtered result. Without `zoom`: points up to the cap, never clusters. With `zoom`: lines and polygons simplified to the pixel of that zoom; without it, they arrive whole (6 decimals). |
| `cap` | Points at most: 5,000 (default and maximum). `truncated: true` when some are left. |
| `cluster` | `{ cell, measure }`: cell size in pixels (60 by default, 10 to 512) and measure of each cluster (`count`, `sum`, `avg`, `min`, `max` of a numeric column). `false`: always points. |
| `select` | The columns returned with each point (`row`), 64 at most. The key (`key`) is the primary key, or the column given in `key`. |
| `extent` | `true`: also returns the extent of the whole filtered result, to fit the map. |
| `where`, `search`, `computed` | The current query of the store, as for [a calculation](https://docs.poad.io/0.93/en/base-de-donnees/calculer-dans-une-liaison/). |

## An index on the position

The extent goes through the index: a GiST index for a PostGIS column, a B-tree index for two numeric columns. On 100,000 points, an extent then answers in a few milliseconds.

```sql
create index gares_geom_idx on public.gares using gist (geom);
-- two numeric columns :
create index gares_lon_lat_idx on public.gares (lon, lat);
```

> A geometry stored as text (WKT or GeoJSON in a `text` column) cannot be loaded by extent: the request is refused (`geo_unsupported_column`). Store it as `geometry` (`ST_GeomFromText`, `ST_GeomFromGeoJSON`) or in two latitude and longitude columns.

## Limits and errors

- 5,000 points, 4,000 clusters, 64 columns per point, 5 seconds (`geo_timeout`), 2 MB per response: refused with 413, `kind: too_large`, code `geo_too_large`. Its help (`hint`) advises, for lines and polygons, to send `zoom` (simplified to the pixel), reduce `bbox` or filter; for points, to reduce `cap`, `select` or `bbox`.
- An extent that crosses the antimeridian is split into two requests; an extent that goes beyond the world is brought back to it.
- An unknown column (`geo_unknown_column`) or a malformed request (`geo_invalid`): error 400 with the path at fault.
- An identical response is kept 2 seconds, and forgotten as soon as the table changes.

## Through the API

```bash
curl -X POST "$URL/rest/v1/gares/geo" \
  -H "apikey: your-public-key" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "geometry": "geom", "bbox": [4.8, 45.7, 4.95, 45.8], "zoom": 12, "select": ["nom"] }'
```

`POST /rest/v1/<table>/geo`; for a function that returns rows (`setof`): `POST /rest/v1/rpc/<function>/geo` with `args`, or `poad.rpcGeo('function', { args, geometry, … })`.

## From an assistant (MCP)

The `db_geo` tool takes the same request, plus `table` (or `rpc`), under the role of the MCP token:

```json
{ "table": "gares", "geometry": "geom",
  "bbox": [-1.2, 44.8, 6.3, 48.9], "zoom": 7,
  "cluster": { "measure": { "fn": "avg", "field": "retard_min" } } }
```

## In the logs

Each load writes a line: `poad logs data event=geo` shows the table, the mode, the number of points of the extent, of points or clusters returned, the zoom, the time and the cache; `tolerance` is added when lines or polygons are simplified. `event=geo_refused` and `event=geo_timeout` give the refusals and timeouts; a size refusal carries `bytes`, `max_bytes`, `shapes`, `zoom` and `tolerance`. Never the extent looked at nor a value. On the application side, `poad logs app event=app_map_load` gives the first load of each map (`read_mode`, points, clusters, extent), `event=app_map_load_error` a refused layer (`store`, `component`, `error_code`, `source_code`, `status`, `request_id` of the `geo_refused` line, `read_mode`, `zoom`), and `poad logs calc=carteGares` everything a map read, server and browser together.
