# Variables et connexions

> Deux endroits pour ce qui change d’un environnement à l’autre. Les variables portent les réglages, et les clés secrètes au coffre. Les connexions portent les services du catalogue et leurs secrets.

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

> **Une variable Texte n’est pas un secret**
> Sa valeur peut finir dans une exécution de flow ou dans un journal. Un mot de passe, un jeton ou une clé d’API va dans une connexion si le service a un connecteur au catalogue, sinon dans une variable Secret (ci-dessous).

## Variables secrètes

**Un seul endroit pour les secrets.** Un service qui a un connecteur (SMTP, stockage S3, fournisseurs d’IA, OVH, Todoist…) passe par une connexion (**Automatisation › Services externes**). Tout autre secret est une variable de type **Secret** de **Réglages › Variables** (**Texte** ou **Secret** à la création), référencée `{{ vars.NOM }}`. Jamais de secret dans une variable `PUBLIC_`, lisible par tout visiteur. Le bandeau de **Réglages › Variables** le rappelle : « Service au catalogue : une Connexion (Automatisation › Services externes). Sinon : une variable Secrète ici. »

- Le secret des hooks et la clé du CAPTCHA (**Utilisateurs › Sécurité**).
- Les secrets des fournisseurs de connexion (**Utilisateurs › Fournisseurs**).
- Les jetons des flows.
- Les en-têtes des [API externes](https://docs.poad.io/0.93/fr/api-externes/).

- Sa valeur va au coffre de l’engine. Elle n’est jamais relue : ni par la console, ni par l’API, ni par le MCP, ni dans les journaux. L’écran dit seulement **Renseignée** ou **À renseigner** ; **Remplacer** en saisit une nouvelle.
- Elle n’apparaît ni dans l’historique des flows (`•••`), ni dans `poad logs`, ni dans un fichier versionné. Le statut d’une exécution de flow renvoyé à une application montre lui aussi `•••` à la place d’une valeur secrète.
- Écrire un secret en clair est refusé : la console propose **Ranger**, qui crée la variable et met la référence `{{ vars.NOM }}` à sa place.
- Lors d’une montée de version, poad range de lui-même les anciens secrets de l’authentification dans des variables : `AUTH_HOOK_SECRET`, `AUTH_CAPTCHA_SECRET`, `AUTH_<FOURNISSEUR>_<CLÉ>`.
- Un flow lancé juste après la création d’une variable la trouve.
- Jamais dans git : le fichier des variables ne garde que son nom, sa description et le fait qu’elle est secrète. Pas de valeur par défaut, pas de valeur par application, jamais `PUBLIC_`.
- Les fonctions (`env.NOM`) et les flows (`{{ vars.NOM }}`) la lisent comme les autres variables, côté serveur ; une API externe la nomme dans sa sécurité. Le SQL du projet et les rôles de l’API ne la lisent pas : `poad.env('NOM')` rend la valeur de repli.
- La colonne **Utilisée par** dit qui la lit (une API externe…) ; un nom cité mais pas encore déclaré est proposé en tête, **À créer**. Une variable ordinaire peut devenir secrète : sa valeur passe au coffre.
- `poad push` et `poad pull` avec `--with-secrets` l’emportent, du coffre au coffre (CLI 2.81.93). MCP : `variable_set` avec `secret: true` ; `variable_list` ne rend jamais une valeur secrète.

> **Ce que « jamais relue » veut dire**
> Aucune route de l’API ni aucun rôle de l’API ne lit le coffre. L’administrateur du projet, lui, a l’éditeur SQL de la console, qui travaille avec tous les droits sur la base : il peut lire le coffre. Donne l’accès à la console à qui tu confierais les clés.

```shell
poad logs variable=TVDB_KEY      # variable_saved, variable_deleted : le nom, jamais la valeur
```

En ligne de commande, le mot de passe SMTP est demandé masqué par `poad setup`, ou lu sur l’entrée standard avec `--smtp-pass-stdin` ; jamais en argument (`smtp.pass=…` est refusé). Une clé d’IA va dans une connexion du projet par `poad ai login <fournisseur>`.

```bash
poad setup mail=smtp smtp.host=smtp.example.com          # mot de passe demandé, masqué
cat smtp-pass.txt | poad setup mail=smtp smtp.host=smtp.example.com --smtp-pass-stdin
poad ai login anthropic                                    # la clé va dans une connexion
```

## Variables publiques

Une variable dont le nom commence par `PUBLIC_` est servie aux applications. L’application n’a plus que deux valeurs figées, l’adresse du projet et sa clé `anon` : tout le reste vient du backend, et une valeur modifiée dans la console arrive aux applications ouvertes.

```typescript
await poad.env.load();                         // au démarrage
poad.env.get('PUBLIC_TITLE');
const stop = poad.env.subscribe((env) => { /* une valeur a changé */ });
```

`poad gen env` écrit les types des variables publiques, pour compléter leurs noms dans l’éditeur.

## Connexions

Une connexion réunit ce qu’il faut pour joindre un service extérieur : une API (Airtable, Notion, OpenAI…), une base, un serveur d’e-mail ou de fichiers. Elle a un type, qui décrit ses champs, ses secrets, son adresse, l’appel de « Tester » et les seuls hôtes qui reçoivent son secret. L’écran Services externes les montre en tuiles, avec leur usage (« utilisée par 3 sources, 2 fonctions, 1 flow ») ; « Nouvelle connexion » ouvre la grille des types, avec une recherche et un filtre par famille (Applications, IA, Bases de données, Infra, Générique).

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
> À la mise à jour, chaque credential existant devient une connexion de son ancien type, sans rien changer à ses valeurs ni à ses usages. Les anciens liens vers l’écran Credentials mènent à Services externes.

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
> Une nouvelle adresse (hôte, port, endpoint…) pour une connexion qui a des secrets : ressaisis-les dans la console, sinon ils partiraient vers une adresse que personne n’a vérifiée. Un autre lieu de stockage : il passe par Stockage › Emplacement, qui dit ce qui sera supprimé.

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

- Réglages › Variables
- Automatisation › Services externes
