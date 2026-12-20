# Lire une source

> Lit une source JSON, GeoJSON, CSV, JSONL, ICS (agenda), XLSX, ODS (classeurs), XML (RSS, Atom…), KML, KMZ ou GPX (fichier d'une étape précédente, fichier envoyé ou adresse http(s), gzip reconnu), garde les colonnes déclarées, convertit leurs valeurs, puis dépose les lignes dans rows.jsonl ou les charge en flux dans la base (load). En mode échantillon (sample), rend les premières lignes et leurs champs, sans rien écrire.

*Le flow remet les paramètres et le credential au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — source-read@1.3.3
- Credential — PostgreSQL
- Conteneur — python:3.14.10-alpine3.24
- Résultat — rows, file, loaded…

## Dans un flow

Dans l’éditeur de flows, l’étape « Lire une source » est dans le groupe « Fichiers » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `source-read@1.3.3`.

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

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `input` | texte | non | — | Fichier à lire. Chemin du fichier sous /files/in : nom de l'étape qui l'a produit, puis nom du fichier. Une seule origine : input, object ou url. |
| `object` | texte | non | — | Objet du Stockage. Objet du Stockage du projet : <bucket>/<chemin>. Le bucket est écrit tel quel (c'est l'autorisation donnée à l'étape) ; le chemin peut être calculé, par exemple depots/{{ trigger.record.name }} dans un flow lancé par un envoi. poad-sources/<chemin> pour un fichier envoyé dans les sources. Lu en flux par l'étape auprès de poad, avec son jeton. Une seule origine : input, object ou url. |
| `url` | texte | non | — | Adresse. Adresse http(s) lue en flux, sans secret (un secret passe par une étape http-request et son credential, puis input). |
| `headers` | code (json) | non | — | En-têtes. En-têtes HTTP sans secret pour url : { "Accept": "text/csv" }. |
| `format` | choix : `json` (JSON), `geojson` (GeoJSON), `csv` (CSV), `jsonl` (JSONL (une ligne JSON par ligne)), `ics` (ICS (agenda iCalendar)), `xlsx` (XLSX (classeur Excel)), `ods` (ODS (classeur OpenDocument)), `xml` (XML (RSS, Atom…)), `kml` (KML), `kmz` (KMZ (KML compressé)), `gpx` (GPX (traces GPS)) | oui | — | Format. |
| `columns` | code (json) | non | — | Colonnes. Objet { "colonne": { "from": "chemin", "transform": "…" } }. from : chemin dans une ligne (nom, a.b, coordinates[0]) ; en GeoJSON, « nom » vaut properties.nom et « geometry » la géométrie ; en CSV, le nom de la colonne d'en-tête, ou sa position "#1" (première colonne) quand son en-tête est vide ou en double. Sans from : le nom de la colonne. transform : text, trim, number, integer, boolean, date, geojson ou json. Obligatoire, sauf en mode échantillon (sample). Champs d'une ligne par format : voir l'aide du paramètre options. |
| `root` | texte | non | — | Tableau des lignes. Chemin du tableau de lignes dans le document (data.items). Par défaut : la racine si c'est un tableau ; features pour du GeoJSON. Ne sert que si `format` vaut `json` ou `geojson`. |
| `csv` | code (json) | non | — | Options CSV. { "delimiter": ",", "header": true, "encoding": "utf-8" }. Sans delimiter : « , », ou « ; » / tabulation / « \| » si la première ligne n'a aucune virgule. Ne sert que si `format` vaut `csv`. |
| `options` | code (json) | non | — | Options du format. Options du lecteur, selon le format. xlsx / ods : { "sheet": "Feuil1" ou 2, "header": 3 ou false } (feuille par nom ou position, ligne d'en-tête ; par défaut la première feuille visible et la première ligne d'au moins deux cellules). ics : { "expand": { "until": "2027-12-31", "from": "2026-01-01", "max": 5000 } } développe les répétitions (RRULE, EXDATE, RECURRENCE-ID) sur la fenêtre ; sans expand, une ligne par VEVENT, règle dans rrule. xml : { "records": "channel/item", "namespaces": { "a": "http://www.w3.org/2005/Atom" } } (chemin des enregistrements, attributs en @nom ; RSS et Atom reconnus seuls). gpx : { "kinds": ["wpt", "rte", "trk"] }. kml / kmz : aucune option (une ligne par Placemark, geometry en GeoJSON). Ne sert que si `format` vaut `ics`, `xlsx`, `ods`, `xml` ou `gpx`. |
| `load` | texte | non | — | Charger dans la base. Identifiant de l'exécution ({{ execution.id }}) : les lignes vont en flux dans _poad.source_rows (COPY, une transaction) au lieu de rows.jsonl. Demande le credential project-db. |
| `sample` | texte | non | — | Échantillon. Nombre de lignes (1 à 1000) : mode échantillon, borné en taille (512 Kio) et en durée (30 s). Rend { sample: { format, rows, fields, complete, details, options } } en sortie, sans fichier ni chargement ; columns devient facultatif et load est ignoré. |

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
| `rows` | nombre | Nombre de lignes lues et écrites (ou chargées). |
| `file` | texte | Sans load : nom du fichier déposé, rows.jsonl, une ligne JSON par ligne, avec les seules colonnes déclarées. |
| `loaded` | booléen | Avec load : vrai, les lignes sont dans _poad.source_rows (run_id = load). |
| `problems` | objet | { count, examples } : valeurs non converties (gardées à null) ; 20 exemples au plus, { row, column, value, message }. |
| `sample` | objet | En mode échantillon : { format, rows, fields, complete, details, options } ; options : celles à écrire dans la déclaration (feuille, en-tête, chemin trouvés). |

Une étape placée après elle lit une clé par le nom de l’étape : `{{ steps.source-read.rows }}`.

Elle peut aussi déposer des fichiers. Ils se voient et se téléchargent dans l’écran Flows, sur l’étape d’une exécution.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `source-read@1.3.3` |
| Image | `python:3.14.10-alpine3.24` |
| Ressources | 1 cœur, 512Mi de mémoire |
| Délai maximal | 3600 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | etl, source, json, geojson, csv, jsonl, ics, xlsx, ods, xml, rss, kml, gpx, import, transformation |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
