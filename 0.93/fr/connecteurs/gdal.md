# GDAL (données géographiques)

> Convertit, reprojette et décrit des données géographiques avec GDAL : vecteur vers un fichier (GeoPackage, GeoJSON, Shapefile zippé, FlatGeobuf, CSV, KML) ou une table PostGIS du projet (couche nommée, plusieurs couches dans un même GeoPackage étape après étape), raster vers GeoTIFF ou COG, et description (couches, champs, SRS, emprise) rendue dans la sortie de l'étape.

*Le flow remet les paramètres et le credential au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — gdal@1.2.0
- Credential — PostgreSQL
- Conteneur — ghcr.io/osgeo/gdal:ubuntu-small-3.13.3
- Résultat — operation, file, table…

## Dans un flow

Dans l’éditeur de flows, l’étape « GDAL (données géographiques) » est dans le groupe « Géographie » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `gdal@1.2.0`.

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

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `operation` | choix : `convert` (Convertir un vecteur (ogr2ogr)), `raster` (Convertir un raster (gdalwarp, gdal_translate)), `info` (Décrire une source (ogrinfo, gdalinfo)) | oui | `"convert"` | Opération. |
| `input` | texte | non | — | Fichier à lire. Fichier d'une étape précédente : <étape>/<fichier> sous /files/in. Une archive ZIP (Shapefile zippé…) est lue en place, un fichier gzip aussi. Une seule source : input, object, url ou source_table. |
| `object` | texte | non | — | Objet du Stockage. Objet du Stockage du projet : <bucket>/<chemin>. Le bucket est écrit tel quel (c'est l'autorisation donnée à l'étape) ; le chemin peut être calculé, par exemple depots/{{ trigger.record.name }}. poad-sources/<chemin> pour un fichier envoyé dans les sources. Lu par l'étape auprès de poad (GET …/object, jeton de l'étape), jamais par la sortie. Une seule source : input, object, url ou source_table. |
| `url` | texte | non | — | Adresse. Adresse http(s) publique, téléchargée par l'étape (jamais par GDAL) par la sortie de l'engine (poad-egress, journal : poad logs egress step=<étape>) : réseau privé, localhost, l'engine et les projets poad sont refusés, chaque redirection est revérifiée. Sans secret : une source protégée passe par une étape http-request et son credential, puis input. |
| `source_table` | texte | non | — | Table source. Table de la base du projet à lire (schéma.table), pour l'exporter en fichier ou la décrire. Demande le credential project-db. Ne sert que si `operation` vaut `convert` ou `info`. |
| `inner_path` | texte | non | — | Fichier dans l'archive. Chemin du jeu de données dans une archive ZIP, s'il y en a plusieurs (COMMUNE/COMMUNE.shp). Sans lui, le seul jeu de données de l'archive. |
| `layer` | texte | non | — | Couche. Couche de la source (GeoPackage à plusieurs couches…). Sans elle : toutes les couches (convert vers un format qui en tient plusieurs, info) ou la seule couche. Ne sert que si `operation` vaut `convert` ou `info`. |
| `destination` | choix : `file` (Fichier d'étape), `table` (Table PostGIS du projet) | non | `"file"` | Destination. Ne sert que si `operation` vaut `convert`. |
| `format` | choix : `gpkg` (GeoPackage (.gpkg)), `geojson` (GeoJSON (.geojson)), `shp_zip` (Shapefile zippé (.shp.zip)), `fgb` (FlatGeobuf (.fgb)), `csv` (CSV, géométrie en WKT (.csv)), `kml` (KML (.kml)) | non | `"gpkg"` | Format du fichier. GeoJSON, FlatGeobuf et CSV tiennent une seule couche. GeoParquet n'est pas proposé : le pilote Parquet n'est pas dans l'image GDAL ubuntu-small. Ne sert que si `operation` vaut `convert` et `destination` vaut `file`. |
| `raster_format` | choix : `cog` (COG, GeoTIFF optimisé pour le cloud (.tif)), `gtiff` (GeoTIFF tuilé (.tif)) | non | `"cog"` | Format du raster. Ne sert que si `operation` vaut `raster`. |
| `output` | texte | non | — | Nom du fichier produit. Lettres, chiffres, « . », « _ » et « - » ; l'extension du format est ajoutée si elle manque. Par défaut : le nom de la source. Un fichier d'étape fait 64 Mio au plus. |
| `layer_name` | texte | non | — | Nom de la couche écrite. Nom de la couche dans le fichier produit (ogr2ogr -nln), 63 caractères au plus. Sans lui : le nom de la couche source. Une seule couche source (précise « layer » si elle en a plusieurs). Ne sert que si `operation` vaut `convert` et `destination` vaut `file`. |
| `append_to` | texte | non | — | Ajouter au GeoPackage. GeoPackage d'une étape précédente (<étape>/<fichier> sous /files/in) : la couche est ajoutée à une copie de ce fichier (ogr2ogr -update), rendue sous le même nom (ou « output »). Enchaîne plusieurs étapes gdal pour un seul fichier à plusieurs couches. Format gpkg seulement. Ne sert que si `operation` vaut `convert` et `destination` vaut `file`. |
| `layer_mode` | choix : `create` (Échouer (create)), `overwrite` (La remplacer (overwrite)), `append` (Ajouter les objets (append)) | non | `"create"` | Si la couche existe déjà. Avec « append_to » : que faire si le GeoPackage a déjà une couche de ce nom. Ne sert que si `operation` vaut `convert` et `destination` vaut `file`. |
| `table` | texte | non | — | Table de destination. schéma.table en minuscules (public.communes ; sans schéma : public). Les schémas système de poad sont refusés. Demande le credential project-db et PostGIS dans la base. Ne sert que si `operation` vaut `convert` et `destination` vaut `table`. |
| `mode` | choix : `create` (Échouer (create)), `overwrite` (La remplacer (overwrite)), `append` (Ajouter les lignes (append)) | non | `"create"` | Si la table existe. Le chargement se fait dans une seule transaction : en cas d'échec, rien n'est écrit. Ne sert que si `operation` vaut `convert` et `destination` vaut `table`. |
| `geometry_column` | texte | non | `"geom"` | Colonne géométrie. Nom de la colonne géométrie d'une table créée (geom). Ne sert que si `operation` vaut `convert` et `destination` vaut `table`. |
| `where` | texte | non | — | Filtre. Filtre attributaire : colonnes, nombres, 'textes', comparaisons, AND, OR, NOT, IN, IS NULL, LIKE, BETWEEN, parenthèses. Ni fonction, ni sous-requête, ni point-virgule. Ne sert que si `operation` vaut `convert`. |
| `select` | texte | non | — | Colonnes gardées. Noms des colonnes séparés par des virgules ; la géométrie est toujours gardée. Sans lui : toutes. Ne sert que si `operation` vaut `convert`. |
| `s_srs` | texte | non | — | SRS de la source. À donner seulement si la source n'en déclare pas (Shapefile sans .prj) : autorité:code, EPSG:2154. Ne sert que si `operation` vaut `convert` ou `raster`. |
| `t_srs` | texte | non | — | Reprojeter vers. SRS d'arrivée, autorité:code : EPSG:4326 (WGS 84), EPSG:2154 (Lambert 93), EPSG:3857. Ni WKT, ni chaîne PROJ. Ne sert que si `operation` vaut `convert` ou `raster`. |
| `geometry_type` | choix : `auto` (Automatique (multi vers PostGIS pour lignes et polygones)), `keep` (Celui de la source), `POINT` (Point), `MULTIPOINT` (MultiPoint), `LINESTRING` (LineString), `MULTILINESTRING` (MultiLineString), `POLYGON` (Polygon), `MULTIPOLYGON` (MultiPolygon), `GEOMETRY` (Géométrie quelconque), `PROMOTE_TO_MULTI` (Promouvoir en multi), `CONVERT_TO_LINEAR` (Courbes converties en lignes) | non | `"auto"` | Type de géométrie. Ne sert que si `operation` vaut `convert`. |
| `make_valid` | booléen | non | `false` | Rendre les géométries valides. Ne sert que si `operation` vaut `convert`. |
| `explode_collections` | booléen | non | `false` | Éclater les collections. Un objet par partie d'une géométrie multiple. Ne sert que si `operation` vaut `convert`. |
| `encoding` | choix : `auto`, `UTF-8`, `CP1252`, `ISO-8859-1`, `ISO-8859-15` | non | `"auto"` | Encodage d'un Shapefile. auto : celui du fichier .cpg, sinon celui que GDAL devine. Les fichiers écrits sont en UTF-8. Ne sert que si `operation` vaut `convert`. |
| `bbox` | texte | non | — | Emprise. xmin,ymin,xmax,ymax : convert garde les objets qui la touchent ; raster découpe l'image. Dans le SRS de la source, ou dans bbox_srs. Ne sert que si `operation` vaut `convert` ou `raster`. |
| `bbox_srs` | texte | non | — | SRS de l'emprise. Ne sert que si `operation` vaut `convert` ou `raster`. |
| `resolution` | texte | non | — | Résolution. Taille d'un pixel dans le SRS d'arrivée : 10 (carré) ou 10,20 (x,y). Ne sert que si `operation` vaut `raster`. |
| `resampling` | choix : `near`, `bilinear`, `cubic`, `cubicspline`, `lanczos`, `average`, `mode`, `min`, `max`, `med`, `q1`, `q3` | non | `"near"` | Rééchantillonnage. near pour des classes (occupation du sol), bilinear ou cubic pour des valeurs continues (altitude). Ne sert que si `operation` vaut `raster`. |
| `compression` | choix : `deflate`, `lzw`, `zstd`, `none` | non | `"deflate"` | Compression. Ne sert que si `operation` vaut `raster`. |
| `info_kind` | choix : `auto` (Automatique (vecteur, sinon raster)), `vector` (Vecteur), `raster` (Raster) | non | `"auto"` | Nature de la source. Ne sert que si `operation` vaut `info`. |
| `max_input_mb` | nombre, de 1 à 4096 | non | `512` | Taille maximale de la source (Mio). Au-delà, le téléchargement s'arrête et l'étape échoue. Le disque de travail de l'étape doit aussi tenir la source et le résultat. |
| `max_seconds` | nombre, de 10 à 3600 | non | `1800` | Durée maximale (s). Téléchargement et GDAL compris : au-delà, GDAL est arrêté, les fichiers temporaires retirés et l'étape échoue. |

Les paramètres s’écrivent dans `params`. Une valeur peut contenir une expression, remplacée à l’exécution : `{{ input.dossier }}`, `{{ vars.API_URL }}`. Un paramètre facultatif absent prend sa valeur par défaut, s’il en a une.

## Credential

Cette étape peut utiliser un credential de type `postgres` (PostgreSQL), facultatif. Crée-le dans l’écran Services externes (une connexion de ce type), puis donne son nom à l’étape : `"credential": "mon-postgres"`.

Connexion à une base PostgreSQL.

| Champ | Type | Obligatoire | Rôle |
| --- | --- | --- | --- |
| `host` | texte | oui | Hôte. |
| `port` | nombre | oui | Port. |
| `database` | texte | oui | Base. |
| `user` | texte | oui | Utilisateur. |
| `password` | secret | oui | Mot de passe. |
| `sslmode` | texte | non | Mode SSL. disable, allow, prefer, require, verify-ca ou verify-full. |

> **Le secret ne quitte pas l’engine**
> Le fichier du flow ne contient que le nom du credential. Ses valeurs sont remises au conteneur au moment de l’exécution ; elles n’apparaissent ni dans une expression, ni dans les journaux.

## Ce que l’étape rend

| Clé | Type | Description |
| --- | --- | --- |
| `operation` | texte | convert, raster ou info. |
| `file` | texte | Nom du fichier d'étape produit (convert vers un fichier, raster) ; les étapes suivantes le lisent sous /files/in/<étape>/<file>. |
| `table` | texte | convert vers une table : schéma.table écrite. |
| `features` | nombre | Nombre d'objets écrits (convert : dans le fichier, toutes couches comprises, ou la table, après l'opération) ou lus (info). |
| `epsg` | nombre | Code EPSG du résultat (première couche) ; null si le SRS n'a pas de code EPSG. |
| `extent` | liste | Emprise du résultat [xmin, ymin, xmax, ymax], dans son SRS. |
| `layers` | liste | convert : couches du résultat (avec append_to, toutes celles du GeoPackage produit), { name, features, geometry_type, epsg, srs, extent, fields: [{ name, type }] }. |
| `info` | objet | info : { kind: vector, driver, layer_count, layers: [{ name, features, geometry_type, geometry_column, epsg, srs, extent, fields }] } ou { kind: raster, driver, width, height, band_count, bands, epsg, srs, resolution, extent, compression }. |
| `raster` | objet | raster : description du fichier produit (mêmes clés que info pour un raster). |
| `source` | objet | Source lue : { label (fichier, adresse sans paramètres ou table), layer, layers }. |
| `destination` | objet | { kind: file, file, format, driver, size } ou { kind: table, schema, table, mode, geometry_column }. |
| `options` | objet | Options appliquées (where, select, s_srs, t_srs, bbox, resolution…). |
| `warnings` | objet | Avertissements de GDAL : { count, examples } (20 exemples au plus) ; chaque ligne est aussi au journal de l'étape. |
| `duration_s` | nombre | Durée de l'étape, en secondes. |

Une étape placée après elle lit une clé par le nom de l’étape : `{{ steps.gdal.operation }}`.

Elle peut aussi déposer des fichiers. Ils se voient et se téléchargent dans l’écran Flows, sur l’étape d’une exécution.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `gdal@1.2.0` |
| Image | `ghcr.io/osgeo/gdal:ubuntu-small-3.13.3@sha256:64250faf833c06d4b21afce4c27190039ba7ab58d70f0eebc87cf77d929c0b40` |
| Ressources | 1 cœur, 2Gi de mémoire |
| Délai maximal | 3600 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | gdal, ogr2ogr, sig, postgis, shapefile, geopackage, geojson, flatgeobuf, geotiff, cog, reprojection, lambert 93, import, export |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
