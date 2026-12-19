# Real-time streams

> Sources that never stop (GTFS-RT, WebSocket, SSE), written as they arrive into a table of the project and pushed in real time.

A stream is a source that never stops: a GTFS-RT feed polled every 30 s, a WebSocket of vessel positions, an SSE feed. poad stays connected, decodes every message and writes it as it arrives into a table of the project, which your applications read and follow in real time.

- **Current state**: one row per key (a train stop, a vessel), updated only when it changes.
- **History**, if you ask for it: one row per change, kept for the time you choose.
- **Broadcast** on a realtime channel, besides the table or instead of it.

## In the console

**Data › Real-time streams** lists the project’s streams with their live state (connected, rate, last message, last error). Each card has **Start** / **Stop**, **Watch live** (the stream’s table, “Live” mode), **Edit** and **Logs**.

1. **New stream**, then pick a **Template**: name, description and declaration fill in; switching template replaces them.
2. **Connection**: if the template needs a connection the project does not have, **Create the connection** creates it in one click (with its key when one is needed).
3. **Try**: a few messages read and decoded, the first rows shown; nothing is written.
4. **Create the stream**: the file `poad/streams/<name>.yaml` is written, the table is created by a migration and the stream starts within seconds.

> **Never overwritten silently**
> A name already taken is refused. A stream that would write into another stream’s table needs an explicit confirmation: the console asks in a dialog, the API and the MCP expect `share_table: true`.

## Templates

| Template | Source | Table | Pace |
| --- | --- | --- | --- |
| SNCF: real-time timetables | GTFS-RT TripUpdates, transport.data.gouv.fr | `sncf_arrets_temps_reel` | every 30 s |
| SNCF: service alerts | GTFS-RT Alerts, transport.data.gouv.fr | `sncf_alertes` | every 2 min |
| GTFS-RT: vehicle positions | GTFS-RT VehiclePositions of your network | `vehicules_positions` | every 15 s |
| AIS: vessel positions | aisstream.io WebSocket (free key) | `navires_positions` | continuous |

### SNCF: real-time timetables

Delays, cancellations and stops of TER, Intercités and TGV trains: one row per stop of each running trip (key `trip_id` + `stop_id`), and 7 days of change history. Open data, no key.

```yaml
# Flux temps réel sncf-horaires (https://docs.poad.io/fr/flux-temps-reel/) : lu par le service streams de l'engine
title: "SNCF : horaires temps réel"
template: sncf-horaires-temps-reel
connection: transport-data-gouv
transport: poll
path: /resource/sncf-gtfs-rt-trip-updates
every: 30s
decoder: gtfs-rt
records:
  path: entity
  each: trip_update.stop_time_update
table: public.sncf_arrets_temps_reel
key:
  - trip_id
  - stop_id
columns:
  trip_id:
    type: text
    from: trip_update.trip.trip_id
  stop_id:
    type: text
    from: $item.stop_id
  ordre:
    type: integer
    from: $index
  date_depart_trajet:
    type: date
    from: trip_update.trip.start_date
  etat_trajet:
    type: text
    from: trip_update.trip.schedule_relationship
  etat_arret:
    type: text
    from: $item.schedule_relationship
  arrivee:
    type: timestamptz
    from: $item.arrival.time
  retard_arrivee_s:
    type: integer
    from: $item.arrival.delay
  depart:
    type: timestamptz
    from: $item.departure.time
  retard_depart_s:
    type: integer
    from: $item.departure.delay
  maj_producteur:
    type: timestamptz
    from: trip_update.timestamp
snapshot: true
history:
  table: public.sncf_arrets_temps_reel_historique
  retention: 7d
  columns:
    - trip_id
    - stop_id
    - etat_trajet
    - etat_arret
    - arrivee
    - retard_arrivee_s
    - depart
    - retard_depart_s
read:
  - anon
  - authenticated
enabled: true
```

### SNCF: service alerts

Works, disruptions, moved stops, text in French. SNCF publishes the description as HTML: `as: html` stores it as readable text (see [Cleaning HTML text](https://docs.poad.io/0.93/en/flux-temps-reel/#cleaning-html-text)).

```yaml
# Flux temps réel sncf-alertes (https://docs.poad.io/fr/flux-temps-reel/) : lu par le service streams de l'engine
title: "SNCF : alertes trafic"
template: sncf-alertes
connection: transport-data-gouv
transport: poll
path: /resource/sncf-gtfs-rt-service-alerts
every: 2m
decoder: gtfs-rt
records: entity
filter:
  where:
    alert:
      exists: true
table: public.sncf_alertes
key: id
columns:
  id:
    type: text
    from: id
  titre:
    type: text
    from: alert.header_text.text
  description:
    type: text
    from: alert.description_text.text
    as: html
  cause:
    type: text
    from: alert.cause
  effet:
    type: text
    from: alert.effect
  debut:
    type: timestamptz
    from: "alert.active_period[0].start"
  fin:
    type: timestamptz
    from: "alert.active_period[0].end"
  entites:
    type: jsonb
    from: alert.informed_entity
snapshot: true
read:
  - anon
  - authenticated
enabled: true
```

### GTFS-RT: vehicle positions

Positions of the buses, trams or trains of a network that publishes a GTFS-RT VehiclePositions feed: one row per vehicle, removed after 10 min without news. Replace `path` with your network’s feed path (and the connection if the network is not on transport.data.gouv.fr).

```yaml
# Flux temps réel gtfs-rt-vehicules (https://docs.poad.io/fr/flux-temps-reel/) : lu par le service streams de l'engine
title: Positions des véhicules
template: gtfs-rt-vehicules
connection: transport-data-gouv
transport: poll
path: /resource/votre-reseau-gtfs-rt-vehicle-positions
every: 15s
decoder: gtfs-rt
records: entity
filter:
  where:
    vehicle:
      exists: true
table: public.vehicules_positions
key: vehicule
columns:
  vehicule:
    type: text
    from: vehicle.vehicle.id
  trip_id:
    type: text
    from: vehicle.trip.trip_id
  route_id:
    type: text
    from: vehicle.trip.route_id
  latitude:
    type: double precision
    from: vehicle.position.latitude
  longitude:
    type: double precision
    from: vehicle.position.longitude
  cap:
    type: real
    from: vehicle.position.bearing
  vitesse_ms:
    type: real
    from: vehicle.position.speed
  etat:
    type: text
    from: vehicle.current_status
  arret:
    type: text
    from: vehicle.stop_id
  vu_a:
    type: timestamptz
    from: vehicle.timestamp
expire: 10m
read:
  - anon
  - authenticated
enabled: true
```

### AIS: vessel positions

AIS vessel positions over WebSocket (aisstream.io, free key created on their site), along mainland France’s coasts: one row per vessel, removed after 30 min without news, 2 days of history, and each batch of positions broadcast on the `navires` channel. `{{secret}}` is replaced by the key when the message is sent, outside the streams service.

```yaml
# Flux temps réel ais-navires (https://docs.poad.io/fr/flux-temps-reel/) : lu par le service streams de l'engine
title: "AIS : positions des navires"
template: ais-navires
connection: aisstream
transport: websocket
path: /v0/stream
subscribe: "{\"APIKey\":\"{{secret}}\",\"BoundingBoxes\":[[[41.2,-5.5],[51.2,9.8]]],\"FilterMessageTypes\":[\"PositionReport\"]}"
decoder: json
records: ""
filter:
  where:
    MessageType: PositionReport
table: public.navires_positions
broadcast:
  channel: navires
  event: positions
  rows: changed
key: mmsi
columns:
  mmsi:
    type: bigint
    from: MetaData.MMSI
  nom:
    type: text
    from: MetaData.ShipName
  latitude:
    type: double precision
    from: Message.PositionReport.Latitude
  longitude:
    type: double precision
    from: Message.PositionReport.Longitude
  cap:
    type: real
    from: Message.PositionReport.TrueHeading
  route_fond:
    type: real
    from: Message.PositionReport.Cog
  vitesse_noeuds:
    type: real
    from: Message.PositionReport.Sog
  statut:
    type: integer
    from: Message.PositionReport.NavigationalStatus
  vu_a:
    type: timestamptz
    from: MetaData.time_utc
expire: 30m
history:
  table: public.navires_positions_historique
  retention: 2d
  columns:
    - mmsi
    - latitude
    - longitude
    - vitesse_noeuds
    - vu_a
read:
  - anon
  - authenticated
batch:
  max: 2000
  every: 2s
enabled: true
```

## The connection

A stream names a connection (`connection:`): it carries the address and the authentication. The SNCF and GTFS-RT templates use `transport-data-gouv`, with no secret. The AIS template uses `aisstream`: its key is typed once in the console, stored in the project vault, never shown again. A stream never holds a secret, and an authentication header in `headers` is refused. Details: [Variables and connections](https://docs.poad.io/0.93/en/variables-et-credentials/).

```yaml
# Point d'accès national aux données de transport (données ouvertes, sans clé)
title: transport.data.gouv.fr (données ouvertes)
base_url: https://proxy.transport.data.gouv.fr
auth:
  type: none
allow:
  methods: [GET]
```

## Try before creating

**Try** (or the MCP’s `stream_test`) reads a few messages, 10 s at most, decodes them and shows the rows ready to be written: number of messages, items, rows, dropped by the filter or without key, unreadable, and the first error. Nothing is written, no table is created.

## The resulting table

- **Current state**: the declared columns, primary key `key`, plus `_updated_at`. A row is rewritten only when it changed: nothing moves when the source repeats itself.
- `snapshot: true` (polling): each response is the full state, a missing key is removed.
- `expire` (WebSocket, SSE): a key not seen for that long is removed.
- **History** (`history`): table `<table>_historique`, one row per change with `_received_at`, purged after `retention`. TimescaleDB hypertable if the extension is installed, otherwise a plain table.
- Deleting a stream removes its file and stops it: **the tables stay**. A migration removes them if you no longer want them.

The tables are created by a migration in `poad/migrations/`, written on save: their structure is versioned like the rest of the database.

## Who can read

RLS is enabled on the stream’s tables. `read: [anon, authenticated]` creates the read policy “flux <name> : lecture” for these roles; without `read`, only the `service_role` key reads. Nobody writes into these tables through the API: only the streams service does. The table’s API and realtime are on from the start.

> **`anon` = everyone**
> The templates open reading to `anon` because their data is public. For private data, remove `anon` from `read`; for a finer rule, add your own policies ([Deciding who sees what](https://docs.poad.io/0.93/en/base-de-donnees/#decide-who-sees-what)).

## Realtime

The stream’s table is published for realtime (`realtime: true`): an application reads the current state then follows its changes, under its RLS. A stream with `broadcast` also sends each batch on a channel (`{ stream, rows }`, `max` rows per message): a map receives the positions without reading the table again.

```typescript
import { createClient } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);

// Read the current state, like any table
const { data: alertes } = await poad.from('sncf_alertes').find({ limit: 20 });

// Follow its changes (RLS decides which rows you receive)
poad.channel('alertes')
  .on('change', { table: 'sncf_alertes' }, (e) => console.log(e.event, e.record))
  .subscribe();

// Or listen to a stream's broadcast (broadcast: navires, event: positions)
poad.channel('navires')
  .on('broadcast', 'positions', (payload) => {
    for (const navire of payload.rows) console.log(navire.mmsi, navire.latitude, navire.longitude);
  })
  .subscribe();
```

## Declaration format

| Key | Default | Role |
| --- | --- | --- |
| `title`, `description` | stream name | display (console, MCP) |
| `connection` | required | name of a connection: address and authentication |
| `transport` | `poll` | `poll` (polled at an interval), `websocket`, `sse` |
| `path` | `/` | path under the connection’s address |
| `method`, `body`, `headers` | `GET` | `poll` request; no authentication header |
| `every` | `30s` | `poll` interval, from 5 s to 1 day |
| `subscribe` | — | WebSocket: first message sent; `{{secret}}` is filled in outside the service |
| `decoder` | `json` | `json`, `gtfs-rt` (GTFS Realtime protobuf, `poll`), `siri-lite` |
| `records` | whole message (`entity` for GTFS-RT) | path of the items, or `{ path, each }`: one row per item of `each` |
| `filter` | — | `where` (equalities, list, `{ exists: true }`), `bbox` `[west, south, east, north]` |
| `table` | required | `public.<nom>` |
| `key` | required | column or list: primary key of the current state |
| `columns` | required | see Columns below |
| `snapshot` | `false` | `poll`: each response is the full state |
| `expire` | — | remove a key not seen for that long (10 s at least) |
| `history` | — | `true` or `{ table, retention, columns }` |
| `realtime` | `true` | table changes served to applications |
| `read` | nothing | roles that read: `anon`, `authenticated` |
| `broadcast` | — | `{ channel, event, private, rows, max }`; `broadcast: trains` is enough |
| `store` | `true` | `false`: broadcast only, no table |
| `batch` | `{ max: 1000, every: 1s }` | write grouping (WebSocket, SSE) |
| `enabled` | `true` | on / off, written by “Start” / “Stop” |

### Columns

| Option | Role |
| --- | --- |
| `type` | `text`, `integer`, `bigint`, `smallint`, `numeric`, `real`, `double precision`, `boolean`, `timestamptz`, `timestamp`, `date`, `jsonb`, `geometry` |
| `from` | path in the item (`trip.trip_id`, `alert.active_period[0].start`); `$item` and `$index` with `each`; `geometry`: `[longitude, latitude]` |
| `as` | `epoch` / `epoch_ms`: date given as a number; `html`: text taken from HTML |
| `value` | constant |
| `description` | column comment |

## Cleaning HTML text

With `as: html` (`text` columns only), poad removes tags, scripts and styles, decodes entities (`&nbsp;`, `&eacute;`…) and turns paragraphs and `<br>` into line breaks. Without this option, the text is kept as is.

```yaml
columns:
  description:
    type: text
    from: alert.description_text.text
    as: html        # "<p>Works <b>between</b> Lyon&nbsp;and Dijon</p>" → "Works between Lyon and Dijon"
```

## In git

Each stream is a file `poad/streams/<name>.yaml`, the same locally and on poad.io. Locally, the console writes it and you commit it; on poad.io, the console commits it for you. You can also write it by hand: poad reads it again within seconds. A wrong declaration does not bring down the other streams: the stream is marked invalid, with the path of each problem.

## API and MCP

| Method | Path | Role |
| --- | --- | --- |
| `GET` | `/streams/v1/streams` | the streams and their live state |
| `POST` | `/streams/v1/streams` | create: `{ name, yaml }`; 409 `stream_exists` if the name is taken, 409 `stream_table_in_use` if the table belongs to another stream (unless `share_table: true`) |
| `GET` · `PUT` · `DELETE` | `/streams/v1/streams/<nom>` | read, replace, delete (tables stay) |
| `POST` | `/streams/v1/streams/<nom>/start` · `stop` | start, stop |
| `POST` | `/streams/v1/streams/<nom>/test` | dry run, nothing written |
| `GET` | `/streams/v1/templates` | the templates |

`service_role` key. The project’s MCP server has the same actions: `stream_list`, `stream_get`, `stream_list_templates`, `stream_test`, `stream_save` (`create: true` refuses a taken name; `share_table: true` to share a table), `stream_set_enabled`, `stream_delete`.

## Logs

Everything goes to the log sink ([Logs](https://docs.poad.io/0.93/en/journaux/)): each line carries `stream=<name>`. Never a message’s content, a row value or the connection’s secret.

```bash
poad logs streams stream=sncf-alertes      # start, polls, written batches, errors
poad logs egress stream=sncf-alertes       # every outgoing call of the stream (GET 200, WebSocket opened…)
poad logs data channel=navires             # realtime broadcasts
```

## Limits

- One streams service per engine: a stream is not shared between two engines.
- SIRI: SIRI Lite (JSON) only, not SIRI XML.
- GTFS-RT: proprietary protobuf extensions are ignored.
- TimescaleDB Apache-2.0 edition: history is purged by poad, without a TimescaleDB retention policy.
