# Charger une carte

> Les points de l’emprise visible, ou leurs grappes calculées par la base au-delà de 2 000 points : une carte lisible avec 100 000 lignes, sous les règles RLS.

Une carte ne lit jamais la page du store : elle demande à la base les points de l’**emprise visible**, sur tout le résultat filtré du store, sous le rôle de l’utilisateur (les règles RLS s’appliquent). Tant qu’il y a au plus 2 000 points dans l’emprise, ou dès le zoom 16, la base rend les points ; au-delà, elle les regroupe en **grappes** sur une grille, avec leur nombre et, si tu le demandes, une mesure (la moyenne d’un retard, par exemple) : c’est la carte de chaleur.

## Dans le designer

Une carte liée à un store a une section **Chargement** dans sa liaison :

- **Points** : *Automatique* (tout le résultat filtré s’il tient sous le plafond, sinon l’emprise visible), *Emprise visible* (toujours), *Tout* (jusqu’au plafond ; au-delà, la carte dit « 5 000 sur 12 400 »).
- **Plafond** : 5 000 points au plus.
- **Grappes** : *Serveur* (au-delà de 2 000 points dans l’emprise, sous le zoom 16, la base rend des bulles comptées), *Navigateur* (les points, regroupés par la carte) ou *Aucune*.
- **Couleur des grappes** (grappes serveur) : le nombre de points, ou la moyenne, la somme, le minimum ou le maximum d’une colonne numérique ; les bulles vont du vert au rouge.

Un clic sur une bulle recadre la carte sur ses points. Chaque fin de mouvement relit l’emprise (après 250 ms de calme) ; le store, lui, ne bouge pas : sa page, ses filtres et sa ligne courante restent les mêmes. Un filtre du store, lui, recharge la carte.

## Plusieurs couches

La liaison de la carte est sa première couche. **Couches**, dans l’inspecteur, en ajoute d’autres : une carte par couche, avec son store, son nom, sa couleur, son trait, son icône, son info-bulle, et les cases **Masquée** et **Bulles**. « + Couche » en ajoute une ; un glisser change l’ordre. La couche du haut de la liste est dessinée au-dessus, comme dans la légende.

- `color=#c70d52` : une couleur fixe ; `by=statut` et `values=exploitée:#1a7f37,fermée` : une couleur par valeur, dans l’ordre donné.
- `line=tirets` (ou `points`, `double`), `width=3`, `radius=6`, `opacity=0.6`.
- `icon=train` : une icône de la bibliothèque sur chaque point ; `icon=svg:public/gare.svg` : une image SVG du projet ; `icons=fret:train,école:school` : une icône par valeur. La légende montre chaque icône.
- `cluster` : les points de cette couche se regroupent en bulles, de la couleur de la couche.
- `tooltip=nom` ou `tooltip={{ row.nom }} ({{ row.voyageurs }})` : l’info-bulle au survol.
- `hidden` : décochée au départ, lue seulement quand on la coche ; `minzoom=8`, `maxzoom=14`.
- 200 caractères par couche, 40 couches au plus. Une couche trop longue est signalée dans sa carte et n’est pas enregistrée.

Le mode **Texte** montre la même chose en lignes : `store|Nom|clé=valeur|…`. Le fichier de l’application et le MCP gardent ce format.

Avec beaucoup d’objets, seuls les points se regroupent en bulles : les lignes et les polygones arrivent toujours, jusqu’à 5 000. Une couche liée à une fonction SQL est lue en entier par `/rpc/<fonction>/geo`, avec ses arguments ; elle est relue quand ils changent.

## Lignes et polygones au zoom

Pour une colonne géométrique, la carte envoie toujours son zoom (niveau entier, arrondi vers le bas), même en mode *Tout*. La base simplifie alors chaque ligne et chaque polygone au **demi-pixel** de MapLibre (tuiles de 512 pixels : tolérance de 360 / (1024 · 2zoom) degrés, soit un demi-pixel à un pixel jusqu’au niveau suivant) et arrondit ses coordonnées à ce pixel : 3 décimales au zoom 5, 5 au zoom 10, 6 dès le zoom 12. Le Postgres de l’engine embarque GEOS 3.15.1 : la base utilise `ST_CoverageSimplify`, et deux polygones voisins (deux communes, par exemple) gardent leur bord commun, sans trou ni chevauchement. Sur une base dont PostGIS est lié à un GEOS plus ancien que 3.12, chaque forme est simplifiée seule (`ST_SimplifyPreserveTopology`). À l’écran, rien ne change ; la réponse, elle, est bien plus légère. À chaque changement de niveau (après 250 ms de calme), la couche est relue à ce niveau. Les points ne bougent pas.

Une carte qui se cadre sur ses données ne lit qu’**une fois** à l’ouverture : elle envoie `fit` (sa taille en pixels, sa marge, son zoom maximal) et le serveur calcule lui-même l’emprise du résultat et le zoom de cadrage (celui de `fitBounds`), simplifie les formes à ce niveau et le rend dans `fit.zoom`.

Une réponse reste limitée à 2 Mo. Une couche refusée (`geo_too_large`) est relue sur l’emprise visible, sauf si la vue contient déjà tout le résultat : cette relecture porte l’en-tête `x-poad-geo-fallback: extent`, et la ligne `geo_refused` la marque `fallback`. Si rien ne passe, la légende la marque en erreur : un « ! » rouge à la place de son symbole, et « Couche trop lourde : zoomez ou filtrez » en bulle. Une seule ligne `app_map_load_error` part au puits (avec le `request_id` de la lecture refusée et `fallback` si le repli a été tenté) et compte dans les erreurs d’affichage de la Vue d’ensemble de l’application.

## Dessiner sur la carte

**Dessin** (point, ligne, polygone, rectangle, sélection) pose une barre sur la carte. L’événement « Dessin » donne `event.geometry` (la dernière forme, en GeoJSON), `event.feature` et `event.features`. Le clic donne `event.lng`, `event.lat` et, sur un objet, `event.key` et `event.properties`.

## Dans la définition d’une application

Le chargement s’écrit dans la liaison de la carte, `data.load`. Sans `data.load`, la carte charge en `auto`, plafond 5 000, grappes serveur. `load` n’existe que sur une carte (`load_not_supported` ailleurs).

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

`select` (64 colonnes au plus) ajoute des colonnes à chaque point, en plus des `fields` de la liaison (une infobulle, une couleur par colonne).

## Avec @poadio/data

```ts
const { data, error } = await poad.from('gares').geo({
  where: { region: 'Auvergne-Rhône-Alpes' },
  geometry: 'geom',                 // ou latitude: 'lat', longitude: 'lon'
  bbox: [-1.2, 44.8, 6.3, 48.9],    // emprise visible [ouest, sud, est, nord]
  zoom: 7,
  select: ['nom', 'retard_min'],
  cluster: { cell: 60, measure: { fn: 'avg', field: 'retard_min' } },
});
```

La réponse dit son `mode` : des points (`features`) ou des grappes (`clusters`). `in_bbox` compte les points de l’emprise ; chaque grappe donne son centre, son nombre de points, sa mesure (`value`) et l’emprise de ses points (un clic zoome dessus). Pour une colonne de lignes ou de polygones, `shapes` les décompte (`in_bbox`, `returned`, `cap`, `truncated`) et donne, avec un zoom, la `tolerance` de leur simplification, en degrés.

```json
{ "mode": "features", "in_bbox": 812, "truncated": false,
  "features": [{ "key": 12, "lng": 4.86, "lat": 45.76, "row": { "nom": "Lyon Part-Dieu", "retard_min": 4.2 } }] }

{ "mode": "clusters", "in_bbox": 48210, "cells": 312, "truncated": false,
  "clusters": [{ "lng": 4.9, "lat": 45.7, "count": 120, "value": 1.3, "bbox": [4.6, 45.5, 5.1, 45.9] }] }
```

## La requête

| Clé | Rôle |
| --- | --- |
| `geometry` | Une colonne PostGIS `geometry` ou `geography`, dans n’importe quel SRID. Une ligne ou un polygone rend aussi sa forme (`geometry`, GeoJSON simplifié au zoom) et un point sur sa surface. |
| `latitude`, `longitude` | À la place de `geometry` : deux colonnes numériques. |
| `bbox`, `zoom` | L’emprise visible en degrés et le zoom de la carte (0 à 24). Sans `bbox` : tout le résultat filtré. Sans `zoom` : des points jusqu’au plafond, jamais de grappes, et des lignes et polygones entiers (6 décimales). Avec `zoom` : lignes et polygones simplifiés au demi-pixel de ce zoom. |
| `cap` | Points au plus : 5 000 (défaut et maximum). `truncated: true` s’il en reste. |
| `cluster` | `{ cell, measure }` : taille de la cellule en pixels (60 par défaut, de 10 à 512) et mesure de chaque grappe (`count`, `sum`, `avg`, `min`, `max` d’une colonne numérique). `false` : toujours des points. |
| `select` | Les colonnes rendues avec chaque point (`row`), 64 au plus. La clé (`key`) est la clé primaire, ou la colonne de `key`. |
| `extent` | `true` : rend aussi l’emprise de tout le résultat filtré, pour recadrer la carte. |
| `fit` | `{ width, height, padding, max_zoom }` : la taille de la carte en pixels (1 à 16 384), sa marge (0 par défaut) et son zoom maximal (24 par défaut), comme `fitBounds`. Le serveur calcule l’emprise de tout le résultat et le zoom de cadrage, simplifie à ce niveau et rend `extent` et `fit: { zoom, tolerance }`. Pas avec `bbox`. |
| `where`, `search`, `computed` | La requête en vigueur du store, comme pour [un calcul](https://docs.poad.io/0.93/fr/base-de-donnees/calculer-dans-une-liaison/). |

## Un index sur la position

L’emprise passe par l’index : un index GiST pour une colonne PostGIS, un index B-tree pour deux colonnes numériques. Sur 100 000 points, une emprise répond alors en quelques millisecondes.

```sql
create index gares_geom_idx on public.gares using gist (geom);
-- deux colonnes numériques :
create index gares_lon_lat_idx on public.gares (lon, lat);
```

> Une géométrie rangée en texte (WKT ou GeoJSON dans une colonne `text`) ne se charge pas par emprise : la requête est refusée (`geo_unsupported_column`). Range-la en `geometry` (`ST_GeomFromText`, `ST_GeomFromGeoJSON`) ou en deux colonnes latitude et longitude.

## Limites et erreurs

- 5 000 points, 4 000 grappes, 64 colonnes par point, 5 secondes (`geo_timeout`), 2 Mo par réponse : refus 413, `kind: too_large`, code `geo_too_large`. Son aide (`hint`) conseille, pour des lignes et polygones, d’envoyer `zoom` (simplification au demi-pixel), de réduire `bbox` ou de filtrer ; pour des points, de réduire `cap`, `select` ou `bbox`.
- Une emprise qui traverse l’antiméridien se découpe en deux requêtes ; une emprise qui déborde du monde y est ramenée.
- Une colonne inconnue (`geo_unknown_column`) ou une requête mal formée (`geo_invalid`) : erreur 400 avec le chemin en cause.
- Une réponse identique est gardée 2 secondes, et oubliée dès que la table change.

## Par l’API

```bash
curl -X POST "$URL/rest/v1/gares/geo" \
  -H "apikey: ta-clé-publique" -H "Authorization: Bearer $JETON" \
  -H "Content-Type: application/json" \
  -d '{ "geometry": "geom", "bbox": [4.8, 45.7, 4.95, 45.8], "zoom": 12, "select": ["nom"] }'
```

`POST /rest/v1/<table>/geo` ; pour une fonction qui rend des lignes (`setof`) : `POST /rest/v1/rpc/<fonction>/geo` avec `args`, ou `poad.rpcGeo('fonction', { args, geometry, … })`.

## Depuis un assistant (MCP)

L’outil `db_geo` prend la même requête, plus `table` (ou `rpc`), sous le rôle du jeton MCP :

```json
{ "table": "gares", "geometry": "geom",
  "bbox": [-1.2, 44.8, 6.3, 48.9], "zoom": 7,
  "cluster": { "measure": { "fn": "avg", "field": "retard_min" } } }
```

Sur poad.io, les captures d’écran que prend le MCP affichent les fonds de carte.

## Dans les journaux

Chaque chargement écrit une ligne : `poad logs data event=geo` montre la table, le mode, le nombre de points de l’emprise, de points ou de grappes rendus, le zoom, le temps et le cache ; `tolerance` et `simplify` (`coverage` : bords communs gardés ; `topology` : forme par forme) s’y ajoutent quand des lignes ou polygones sont simplifiés, `fit_zoom` pour une lecture cadrée. `event=geo_refused` et `event=geo_timeout` donnent les refus et les délais dépassés ; un refus de taille porte `bytes`, `max_bytes`, `shapes`, `zoom`, `tolerance`, `simplify`, `fit` et `fallback` (le client relira l’emprise visible). Jamais l’emprise regardée ni une valeur. Côté application, `poad logs app event=app_map_load` donne le premier chargement de chaque carte (`read_mode`, points, grappes, emprise, `fit`), `event=app_map_load_error` une couche refusée (`store`, `component`, `error_code`, `source_code`, `status`, `request_id` de la ligne `geo_refused`, `read_mode`, `zoom`, `fallback`), et `poad logs calc=carteGares` tout ce qu’a lu une carte, serveur et navigateur ensemble.
