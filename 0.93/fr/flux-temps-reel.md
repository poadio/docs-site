# Flux temps réel

> Des sources qui ne s’arrêtent jamais (GTFS-RT, WebSocket, SSE), écrites au fil de l’eau dans une table du projet et diffusées en temps réel.

Un flux est une source qui ne s’arrête jamais : un fil GTFS-RT interrogé toutes les 30 s, un WebSocket de positions de navires, un flux SSE. poad s’y connecte en continu, décode chaque message et l’écrit au fil de l’eau dans une table du projet, que tes applications lisent et suivent en temps réel.

- **État courant** : une ligne par clé (un arrêt de train, un navire), mise à jour seulement quand elle change.
- **Historique**, si tu le demandes : une ligne par changement, gardée le temps choisi.
- **Diffusion** sur un canal du temps réel, en plus de la table ou à sa place.

## Dans la console

**Data › Flux temps réel** liste les flux du projet avec leur état en direct (connecté, débit, dernier message, dernière erreur). Chaque carte a **Démarrer** / **Arrêter**, **Voir en direct** (la table du flux, mode « En direct »), **Modifier** et **Journaux**.

1. **Nouveau flux**, puis choisis un **Modèle** : le nom, la description et la déclaration se remplissent ; changer de modèle les remplace.
2. **Connexion** : si le modèle demande une connexion que le projet n’a pas, **Créer la connexion** la crée en un clic (avec sa clé quand il en faut une).
3. **Essayer** : quelques messages lus et décodés, les premières lignes affichées ; rien n’est écrit.
4. **Créer le flux** : le fichier `poad/streams/<nom>.yaml` est écrit, la table naît par une migration et le flux démarre dans les secondes qui suivent.

> **Jamais d’écrasement en douce**
> Un nom déjà pris est refusé. Un flux qui écrirait dans la table d’un autre flux demande une confirmation explicite : la console la pose dans une boîte de dialogue, l’API et le MCP attendent `share_table: true`.

## Les modèles

| Modèle | Source | Table | Rythme |
| --- | --- | --- | --- |
| SNCF : horaires temps réel | GTFS-RT TripUpdates, transport.data.gouv.fr | `sncf_arrets_temps_reel` | toutes les 30 s |
| SNCF : alertes trafic | GTFS-RT Alerts, transport.data.gouv.fr | `sncf_alertes` | toutes les 2 min |
| GTFS-RT : positions des véhicules | GTFS-RT VehiclePositions de ton réseau | `vehicules_positions` | toutes les 15 s |
| AIS : positions des navires | WebSocket aisstream.io (clé gratuite) | `navires_positions` | en continu |

### SNCF : horaires temps réel

Retards, suppressions et arrêts des TER, Intercités et TGV : une ligne par arrêt de chaque trajet en cours (clé `trip_id` + `stop_id`), et 7 jours d’historique des changements. Données ouvertes, sans clé.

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

### SNCF : alertes trafic

Travaux, perturbations, arrêts déplacés, texte en français. La SNCF publie la description en HTML : `as: html` la range en texte lisible (voir [Nettoyer un texte HTML](https://docs.poad.io/0.93/fr/flux-temps-reel/#nettoyer-un-texte-html)).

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

### GTFS-RT : positions des véhicules

Les positions des bus, trams ou trains d’un réseau qui publie un flux GTFS-RT VehiclePositions : une ligne par véhicule, retirée après 10 min sans nouvelles. Remplace `path` par le chemin du flux de ton réseau (et la connexion si le réseau n’est pas sur transport.data.gouv.fr).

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

### AIS : positions des navires

Les positions AIS des navires par WebSocket (aisstream.io, clé gratuite créée sur leur site), sur les côtes de France métropolitaine : une ligne par navire, retirée après 30 min sans nouvelles, 2 jours d’historique, et chaque lot de positions diffusé sur le canal `navires`. `{{secret}}` est remplacé par la clé au moment de l’envoi, hors du service des flux.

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

## La connexion

Un flux nomme une connexion (`connection:`) : elle porte l’adresse et l’authentification. Les modèles SNCF et GTFS-RT utilisent `transport-data-gouv`, sans secret. Le modèle AIS utilise `aisstream` : sa clé est saisie une fois dans la console, rangée au coffre du projet, jamais réaffichée. Un flux ne contient jamais de secret, et un en-tête d’authentification dans `headers` est refusé. Détail : [Variables et connexions](https://docs.poad.io/0.93/fr/variables-et-credentials/).

```yaml
# Point d'accès national aux données de transport (données ouvertes, sans clé)
title: transport.data.gouv.fr (données ouvertes)
base_url: https://proxy.transport.data.gouv.fr
auth:
  type: none
allow:
  methods: [GET]
```

## Essayer avant de créer

**Essayer** (ou `stream_test` du MCP) lit quelques messages, 10 s au plus, les décode et montre les lignes prêtes : nombre de messages, d’éléments, de lignes, écartés par le filtre ou sans clé, illisibles, et la première erreur. Rien n’est écrit, aucune table n’est créée.

## La table produite

- **État courant** : les colonnes déclarées, clé primaire `key`, plus `_updated_at`. Une ligne n’est réécrite que si elle a changé : rien ne bouge quand la source répète la même chose.
- `snapshot: true` (interrogation) : chaque réponse est l’état complet, une clé absente est retirée.
- `expire` (WebSocket, SSE) : une clé pas revue depuis cette durée est retirée.
- **Historique** (`history`) : table `<table>_historique`, une ligne par changement avec `_received_at`, purgée après `retention`. Hypertable TimescaleDB si l’extension est installée, sinon table ordinaire.
- Supprimer un flux retire son fichier et l’arrête : **les tables restent**. Une migration les retire si tu n’en veux plus.

Les tables naissent par une migration de `poad/migrations/`, écrite à l’enregistrement : leur structure est versionnée comme le reste de la base.

## Qui peut lire

Le RLS est activé sur les tables du flux. `read: [anon, authenticated]` crée la politique de lecture « flux <nom> : lecture » pour ces rôles ; sans `read`, seule la clé `service_role` lit. Personne n’écrit dans ces tables par l’API : seul le service des flux y écrit. L’API et le temps réel de la table sont activés d’office.

> **`anon` = tout le monde**
> Les modèles ouvrent la lecture à `anon` parce que leurs données sont publiques. Pour des données privées, retire `anon` de `read` ; pour une règle plus fine, ajoute tes politiques ([Décider qui voit quoi](https://docs.poad.io/0.93/fr/base-de-donnees/#decider-qui-voit-quoi)).

## Temps réel

La table du flux est publiée pour le temps réel (`realtime: true`) : une application lit l’état courant puis suit ses changements, sous son RLS. Un flux avec `broadcast` diffuse aussi chaque lot sur un canal (`{ stream, rows }`, `max` lignes par message) : une carte reçoit les positions sans relire la table.

```typescript
import { createClient } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);

// Lire l'état courant, comme toute table
const { data: alertes } = await poad.from('sncf_alertes').find({ limit: 20 });

// Suivre ses changements (le RLS décide des lignes reçues)
poad.channel('alertes')
  .on('change', { table: 'sncf_alertes' }, (e) => console.log(e.event, e.record))
  .subscribe();

// Ou écouter la diffusion d'un flux (broadcast: navires, event: positions)
poad.channel('navires')
  .on('broadcast', 'positions', (payload) => {
    for (const navire of payload.rows) console.log(navire.mmsi, navire.latitude, navire.longitude);
  })
  .subscribe();
```

## Format de la déclaration

| Clé | Défaut | Rôle |
| --- | --- | --- |
| `title`, `description` | nom du flux | présentation (console, MCP) |
| `connection` | obligatoire | nom d’une connexion : adresse et authentification |
| `transport` | `poll` | `poll` (interrogé à intervalle), `websocket`, `sse` |
| `path` | `/` | chemin sous l’adresse de la connexion |
| `method`, `body`, `headers` | `GET` | requête de `poll` ; aucun en-tête d’authentification |
| `every` | `30s` | intervalle de `poll`, de 5 s à 1 jour |
| `subscribe` | — | WebSocket : premier message envoyé ; `{{secret}}` y est posé hors du service |
| `decoder` | `json` | `json`, `gtfs-rt` (protobuf GTFS Realtime, `poll`), `siri-lite` |
| `records` | message entier (`entity` en GTFS-RT) | chemin des éléments, ou `{ path, each }` : une ligne par élément de `each` |
| `filter` | — | `where` (égalités, liste, `{ exists: true }`), `bbox` `[ouest, sud, est, nord]` |
| `table` | obligatoire | `public.<nom>` |
| `key` | obligatoire | colonne ou liste : clé primaire de l’état courant |
| `columns` | obligatoire | voir Colonnes ci-dessous |
| `snapshot` | `false` | `poll` : chaque réponse est l’état complet |
| `expire` | — | retirer une clé pas revue depuis cette durée (10 s au moins) |
| `history` | — | `true` ou `{ table, retention, columns }` |
| `realtime` | `true` | changements de la table servis aux applications |
| `read` | rien | rôles qui lisent : `anon`, `authenticated` |
| `broadcast` | — | `{ channel, event, private, rows, max }` ; `broadcast: trains` suffit |
| `store` | `true` | `false` : diffusion seule, aucune table |
| `batch` | `{ max: 1000, every: 1s }` | regroupement des écritures (WebSocket, SSE) |
| `enabled` | `true` | marche / arrêt, écrit par « Démarrer » / « Arrêter » |

### Colonnes

| Option | Rôle |
| --- | --- |
| `type` | `text`, `integer`, `bigint`, `smallint`, `numeric`, `real`, `double precision`, `boolean`, `timestamptz`, `timestamp`, `date`, `jsonb`, `geometry` |
| `from` | chemin dans l’élément (`trip.trip_id`, `alert.active_period[0].start`) ; `$item` et `$index` avec `each` ; `geometry` : `[longitude, latitude]` |
| `as` | `epoch` / `epoch_ms` : date donnée en nombre ; `html` : texte tiré d’un HTML |
| `value` | constante |
| `description` | commentaire de la colonne |

## Nettoyer un texte HTML

Avec `as: html` (colonnes `text` seulement), poad retire les balises, scripts et styles, décode les entités (`&nbsp;`, `&eacute;`…) et change les paragraphes et `<br>` en sauts de ligne. Sans cette option, le texte est gardé tel quel.

```yaml
columns:
  description:
    type: text
    from: alert.description_text.text
    as: html        # « <p>Travaux <b>entre</b> Lyon&nbsp;et Dijon</p> » → « Travaux entre Lyon et Dijon »
```

## Dans git

Chaque flux est un fichier `poad/streams/<nom>.yaml`, le même en local et sur poad.io. En local, la console l’écrit et tu le commites ; sur poad.io, la console le commite pour toi. Tu peux aussi l’écrire à la main : poad le relit dans les secondes qui suivent. Une déclaration fausse ne fait pas tomber les autres flux : le flux est marqué invalide, avec le chemin de chaque problème.

## API et MCP

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| `GET` | `/streams/v1/streams` | les flux et leur état en direct |
| `POST` | `/streams/v1/streams` | créer : `{ name, yaml }` ; 409 `stream_exists` si le nom est pris, 409 `stream_table_in_use` si la table est celle d’un autre flux (sauf `share_table: true`) |
| `GET` · `PUT` · `DELETE` | `/streams/v1/streams/<nom>` | lire, remplacer, supprimer (les tables restent) |
| `POST` | `/streams/v1/streams/<nom>/start` · `stop` | démarrer, arrêter |
| `POST` | `/streams/v1/streams/<nom>/test` | essai sans rien écrire |
| `GET` | `/streams/v1/templates` | les modèles |

Clé `service_role`. Le serveur MCP du projet a les mêmes gestes : `stream_list`, `stream_get`, `stream_list_templates`, `stream_test`, `stream_save` (`create: true` refuse un nom pris ; `share_table: true` pour partager une table), `stream_set_enabled`, `stream_delete`.

## Journaux

Tout passe par le puits de logs ([Journaux](https://docs.poad.io/0.93/fr/journaux/)) : chaque ligne porte `stream=<nom>`. Jamais le contenu d’un message, une valeur de ligne ni le secret de la connexion.

```bash
poad logs streams stream=sncf-alertes      # démarrage, interrogations, lots écrits, erreurs
poad logs egress stream=sncf-alertes       # chaque appel sortant du flux (GET 200, WebSocket ouvert…)
poad logs data channel=navires             # diffusions du temps réel
```

## Limites

- Un seul service de flux par engine : un même flux ne se partage pas entre deux engines.
- SIRI : SIRI Lite (JSON) seulement, pas SIRI XML.
- GTFS-RT : les extensions propriétaires du protobuf sont ignorées.
- TimescaleDB en édition Apache-2.0 : l’historique est purgé par poad, sans politique de rétention de TimescaleDB.
