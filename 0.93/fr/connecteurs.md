# Connecteurs

> Un connecteur est une étape de flow prête à l’emploi : une requête HTTP, une requête SQL, l’analyse d’un fichier. Chacun tourne dans son propre conteneur, et a sa page dans cette documentation, tirée du catalogue de l’engine.

*Le flow remet ses paramètres et son credential au conteneur. Le conteneur rend un résultat, que lisent les étapes suivantes.*

- Étape connecteur — http-request@1.0.0
- Paramètres — valeurs et expressions
- Credential — remis à l’exécution
- Conteneur — image à version fixe
- Résultat — lu par les étapes suivantes

## Le catalogue de l’engine

6 connecteurs dans le catalogue de l’engine. Chacun a sa page : ses paramètres, le credential qu’il attend, ce qu’il rend, et une étape prête à copier.

### Code

- [Image Docker](https://docs.poad.io/0.93/fr/connecteurs/custom-image/) `custom-image@1.0.0` — Exécute n'importe quelle image Docker comme étape du flow.

### Internet

- [Requête HTTP](https://docs.poad.io/0.93/fr/connecteurs/http-request/) `http-request@1.2.0` — Appelle une adresse HTTP ou HTTPS et rend le code, les en-têtes et le corps de la réponse.

### Bases de données

- [PostgreSQL](https://docs.poad.io/0.93/fr/connecteurs/postgres/) `postgres@1.0.0` — Exécute une requête SQL sur une base PostgreSQL et rend les lignes en JSON.

### Fichiers

- [Lire une source](https://docs.poad.io/0.93/fr/connecteurs/source-read/) `source-read@1.3.3` — Lit une source JSON, GeoJSON, CSV, JSONL, ICS (agenda), XLSX, ODS (classeurs), XML (RSS, Atom…), KML, KMZ ou GPX (fichier d'une étape précédente, fichier envoyé ou adresse http(s), gzip reconnu), garde les colonnes déclarées, convertit leurs valeurs, puis dépose les lignes dans rows.jsonl ou les charge en flux dans la base (load). En mode échantillon (sample), rend les premières lignes et leurs champs, sans rien écrire.

### Vidéo

- [Informations sur un média](https://docs.poad.io/0.93/fr/connecteurs/mediainfo/) `mediainfo@0.1.0` — Lit la durée, le codec et les dimensions d'un fichier audio ou vidéo. Provisoire : mediainfo est installé au démarrage (apk) faute d'image dédiée épinglée.

### Géographie

- [GDAL (données géographiques)](https://docs.poad.io/0.93/fr/connecteurs/gdal/) `gdal@1.2.0` — Convertit, reprojette et décrit des données géographiques avec GDAL : vecteur vers un fichier (GeoPackage, GeoJSON, Shapefile zippé, FlatGeobuf, CSV, KML) ou une table PostGIS du projet (couche nommée, plusieurs couches dans un même GeoPackage étape après étape), raster vers GeoTIFF ou COG, et description (couches, champs, SRS, emprise) rendue dans la sortie de l'étape.

## Une étape connecteur

Dans l’éditeur de flows, les connecteurs sont rangés par groupe dans la palette de gauche : tu en glisses un sur le graphe, puis tu le règles dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`.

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

| Clé | Rôle |
| --- | --- |
| `connector` | Le connecteur et sa version : `<identifiant>@<version>`. |
| `params` | Ses paramètres. La page de chaque connecteur en donne la liste. |
| `connection` | Le nom d’une connexion (écran Services externes), pour un connecteur qui appelle par la sortie de l’engine (« Requête HTTP » 1.2.0 et plus). |
| `credential` | Le nom d’une connexion du type que le connecteur attend (ancienne clé, toujours acceptée). |
| `retry` | Nouvelles tentatives après un échec : `count` (0 à 5), `delaySeconds`, `backoff` (`fixed` ou `exponential`). |
| `timeoutSeconds` | Délai maximal de l’étape. Il remplace celui du connecteur. |
| `onError` | `stop` arrête le flow sur un échec, `continue` passe à la suite. |
| `when` | `failed` : l’étape ne part que si une étape en amont a échoué (même après un arrêt) ; `always` : dans les deux cas. Absent : quand tout va bien. |
| `store` | Écrit un fichier produit par l’étape dans le Stockage du projet, à sa fin : `{ "file", "object": "<bucket>/<chemin>", "contentType", "upsert" }`, ou une liste. |
| `timeoutSeconds` | Sur une étape `function`, la passerelle attend la fonction ce délai, 900 s au plus (15 min) ; un appel public garde son délai ordinaire. |

## Écrire dans le Stockage

Une étape connecteur ou fonction déclare où vont les fichiers qu’elle produit (`/files/out` d’un conteneur, `putFile` d’une fonction) avec `store`. À la fin de l’étape, poad écrit chaque fichier dans le bucket nommé, avec la clé de service : ni l’étape ni la sortie de l’engine n’y touchent.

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

- Le bucket s’écrit tel quel, comme pour la lecture (`object` de source-read et gdal) : c’est l’autorisation donnée à l’étape. Les buckets internes de poad sont refusés.
- Le chemin peut être calculé avec le déclencheur, les entrées, les étapes en amont ou l’étape elle-même (`{{ steps.convertir.file }}`). Il est vérifié à l’exécution : ni « .. », ni segment vide.
- `file` se lit seul quand l’étape n’a produit qu’un fichier. Sans `upsert: true`, un objet qui existe déjà fait échouer l’étape.
- La sortie de l’étape reçoit `stored` : `[{ file, object, size }]`. Chaque écriture laisse une ligne dans `poad logs flows`.
- Un flow qui regarde un bucket (déclencheur « Envoi d’un fichier ») ne peut pas écrire sous le préfixe qu’il regarde : il se relancerait sans fin. Écris ailleurs ou resserre le préfixe. Deux flows qui se relancent l’un l’autre restent possibles : le débit du déclencheur (120 par minute par défaut) les freine.

## En cas d’échec

Une étape avec `"when": "failed"` part quand une étape en amont a échoué, même si cet échec arrête le flow : elle peut prévenir quelqu’un ou écrire un statut. Le flow reste en échec.

```json
{
  "id": "alerte",
  "name": "alerte",
  "type": "email",
  "when": "failed",
  "params": {
    "to": "equipe@exemple.fr",
    "subject": "Échec du flow {{ execution.flow }}",
    "text": "{{ execution.error.step }} : {{ execution.error.message }} ({{ execution.error.code }})"
  }
}
```

| Expression | Valeur |
| --- | --- |
| `{{ steps.convertir.error.message }}` | Le message de l’étape en échec, tel qu’il est dans l’exécution. |
| `{{ steps.convertir.error.code }}` | `timeout`, `exit_code` (avec `exit_code`), `http_error` (avec `status`), `store_failed`, `unresolved_reference`, `cancelled`, `step_failed`… |
| `{{ execution.error }}` | La première étape en échec de l’exécution : `{ step, message, code }`. |

## Lire le résultat

Une étape rend un objet. Les étapes placées après elle le lisent par son nom : `{{ steps.appel.status }}`. La page de chaque connecteur liste les clés qu’il rend.

- Ce que le conteneur écrit sur sa sortie n’est pas son résultat : ce sont ses journaux, visibles dans l’écran Journaux et sur l’étape d’une exécution.
- Quand l’étape échoue, son réglage « En cas d’échec » décide si le flow s’arrête ou continue.

## Versions et images

Une étape désigne toujours une version précise du connecteur, et chaque version fixe celle de son image Docker : un flow donne le même résultat demain qu’aujourd’hui.

Le catalogue est fourni avec l’engine. Après une mise à jour (`poad upgrade`), les connecteurs qu’elle apporte apparaissent dans la palette de l’éditeur et dans cette documentation, sans autre réglage.

> **Aucun connecteur ne fait ce qu’il te faut ?**
> Le connecteur « Image Docker » exécute l’image de ton choix comme étape du flow, et une étape « Fonction » appelle une fonction de ton projet.

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
