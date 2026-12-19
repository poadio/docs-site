# Variables et connexions

> Deux endroits pour ce qui change d’un environnement à l’autre. Les variables portent ce qui peut se lire. Les connexions portent les services extérieurs et leurs secrets.

*Même code partout : seule la valeur change, et un secret ne sort jamais de l’engine.*

- Variable — API_URL, PUBLIC_TITLE
- Lue partout — fonctions, flows, SQL, application
- Connexion — type, valeurs au coffre
- Sortie de l’engine — secret vers les hôtes du type

## Variables

Une variable a une valeur par défaut, propre au projet, et peut avoir une valeur propre à cet engine. Le même projet tourne ainsi en local et en production sans changer une ligne.

| Depuis | Comment la lire |
| --- | --- |
| Une fonction du projet | `env.API_URL` |
| Une étape de flow | `{{ vars.API_URL }}` |
| Du SQL (fonction, politique) | `poad.env('API_URL', 'valeur de repli')` |
| L’application | `poad.env.get('PUBLIC_TITLE')`, pour les variables `PUBLIC_` seulement |

> **Une variable n’est pas un secret**
> Sa valeur peut finir dans une exécution de flow ou dans un journal. Un mot de passe, un jeton ou une clé d’API se range dans une connexion.

## Variables publiques

Une variable dont le nom commence par `PUBLIC_` est servie aux applications. L’application n’a plus que deux valeurs figées, l’adresse du projet et sa clé `anon` : tout le reste vient du backend, et une valeur modifiée dans la console arrive aux applications ouvertes.

```typescript
await poad.env.load();                         // au démarrage
poad.env.get('PUBLIC_TITLE');
const stop = poad.env.subscribe((env) => { /* une valeur a changé */ });
```

`poad gen env` écrit les types des variables publiques, pour compléter leurs noms dans l’éditeur.

## Connexions

Une connexion réunit ce qu’il faut pour joindre un service extérieur : une API (Airtable, Notion, OpenAI…), une base, un serveur d’e-mail ou de fichiers. Elle a un type, qui décrit ses champs, ses secrets, son adresse, l’appel de « Tester » et les seuls hôtes qui reçoivent son secret. L’écran Connexions les montre en tuiles, avec leur usage (« utilisée par 3 sources, 2 fonctions, 1 flow ») ; « Nouvelle connexion » ouvre la grille des types, avec une recherche et un filtre par famille (Applications, IA, Bases de données, Infra, Générique).

- Les valeurs sont au coffre de la base, une par environnement : la production et un environnement cloné ont chacun les leurs. Un secret est chiffré et n’est jamais réaffiché ; en modification, un champ secret laissé vide garde sa valeur.
- « Tester » éprouve les valeurs avant même d’enregistrer : meta fait un appel par la sortie, et rend un statut et une durée, jamais le corps de la réponse ni un secret.
- Hôtes autorisés : le secret ne part que vers les hôtes déclarés par le type (`api.airtable.com` pour Airtable), même après une redirection. Une adresse hors de ces hôtes est refusée (`egress_secret_host_refused`) ; les types génériques autorisent l’hôte de l’adresse choisie.
- Options avancées : règles de sortie (débit `5/s`, délai `30s`, chemins et méthodes permis, réessai sur 429 et 5xx). Les défauts du type s’appliquent tant que rien n’est saisi.
- Le code l’appelle par son nom : `await env.MON_AIRTABLE.fetch('/v0/…')` dans une fonction, `connection: mon-airtable` dans une étape de flow. La clé `credential:` des flows reste acceptée.
- Une connexion utilisée ne se supprime qu’après un avertissement qui liste son usage ; celle d’un réglage (IA, E-mails, Stockage) se remplace d’abord sur l’écran de ce réglage.

## Types de connexion et catalogue

Les types viennent de trois endroits, dans cet ordre : ceux du projet (`poad/connections/types/<id>.yaml`, avec une icône `<id>.svg` facultative), le catalogue public `poadio/connections-catalog`, embarqué dans l’engine à une version épinglée (hors ligne, reproductible), et les anciens types de credentials, gardés pour les connexions migrées mais plus proposés à la création.

Un type du projet porte le même identifiant qu’un type du catalogue le remplace. Un type peut en étendre un autre (`extends: generique-bearer`) : le catalogue dérive ainsi ses grands connecteurs des génériques.

> **Credentials devenus connexions**
> À la mise à jour, chaque credential existant devient une connexion de son ancien type, sans rien changer à ses valeurs ni à ses usages. Les anciens liens vers l’écran Credentials mènent à Connexions.

## Sources d’API

Une connexion dont le type sait lire en table (Airtable, Notion, NocoDB, Calendly, Google Sheets…) devient une source : écran Sources, « Nouvelle source », origine « Connecteur ». Choisis la connexion (ou crées-en une), l’objet niveau par niveau (une base, puis une table…), des paramètres facultatifs décrits par le type (une vue, une formule de filtre), lis un aperçu, garde les colonnes voulues.

| Mode | Ce qu’il fait |
| --- | --- |
| Direct | Table étrangère : rien n’est copié, hors quota. Chaque requête lit l’API par la sortie de l’engine ; les filtres simples que le type sait traduire sont transmis à l’API. |
| Synchronisé | Copie relue périodiquement par un flow (toutes les heures par défaut) ; elle compte dans le quota du projet et demande une clé. |

Une connexion Postgres mène à l’assistant de table liée, prérempli. La table liée MySQL arrive avec poad 0.70.

## Qui peut les modifier

Seule l’administration du projet les modifie : la console, le CLI, ou un appel avec la clé `service_role`. Le code du projet ne fait que lire. Changer une variable agit tout de suite sur les fonctions et les flows qui la lisent.

## Ce que git garde

Ce que la console règle ici est écrit dans le projet, sans aucune valeur secrète, et suit git : un fichier changé (git checkout, `poad pull`, déploiement) est appliqué en quelques secondes.

```json
{
  "version": 1,
  "credentials": [
    {
      "name": "smtp-main",
      "type": "smtp",
      "label": "E-mails",
      "values": {
        "from": "noreply@example.com",
        "host": "smtp.example.com",
        "port": 587
      },
      "secrets": [
        "password"
      ]
    }
  ],
  "uses": {
    "auth.smtp": "smtp-main",
    "storage.backend": null
  }
}
```

`values` : les champs non secrets (hôte, port, expéditeur, région, endpoint, bucket…). `secrets` : seulement les noms des secrets, à saisir dans chaque environnement. `uses` : où sert chaque connexion ; `"storage.backend": null` dit le disque de l’engine. Une connexion attendue par le fichier et absente de l’environnement reprend ses valeurs à sa création : il ne reste qu’à taper les secrets.

> **Ce qui n’est jamais appliqué tout seul**
> Une nouvelle adresse (hôte, port, endpoint…) pour une connexion qui a des secrets : ressaisis-les dans la console, sinon ils partiraient vers une adresse que personne n’a vérifiée. Un autre lieu de stockage : il passe par Stockage › Réglages, qui dit ce qui sera supprimé.

Le fournisseur et les modèles d’IA par défaut choisis dans l’écran IA sont rangés de la même façon dans `poad/ai/settings.json`. Ils passent avant `[ai]` de `poad/config.toml`, qui continue de servir quand le fichier ne fixe rien.

```json
{
  "default_provider": "anthropic",
  "models": {
    "anthropic": "claude-sonnet-5-5"
  }
}
```

## Dans la console

- Projet › Variables
- Projet › Connexions
