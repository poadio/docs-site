# API publiée

> Une API publiée ouvre une partie de ton projet à des tiers : partenaires, clients, autres systèmes. Tu choisis les routes, tu remets une clé à chaque consommateur, et la documentation se publie toute seule.

*Le consommateur ne connaît que l’adresse de l’API et sa clé. Chaque route sert quelque chose que le projet a déjà.*

- Consommateur — partenaire, autre système
- Clé — scopes, débit, quota
- Route — /api/v1/regions
- Source — table, vue, requête, fonction, flow
- Réponse — JSON, documentée

## À quoi elle sert

`/rest/v1` est l’API de ta propre application : elle expose les tables, et ce sont les règles RLS et la session de l’utilisateur qui décident de ce qu’il voit. Elle n’est pas faite pour être donnée à un tiers.

L’API publiée, à `/api/<version>/…`, est faite pour eux. Elle ne montre que les routes que tu déclares, avec les colonnes et les filtres que tu choisis. Chaque consommateur a sa clé, ses droits et ses limites, et tu vois ce qu’il appelle.

| Question | API de données (/rest/v1) | API publiée (/api/<version>) |
| --- | --- | --- |
| Pour qui | Ton application | Des tiers |
| Qui appelle | Un utilisateur connecté, ou la clé anon | Un consommateur, avec sa clé |
| Ce qui est visible | Les tables, selon les règles RLS | Les routes déclarées, rien d’autre |
| Ce qui change dans le temps | Suit la base | Une version publiée ne bouge plus : la suivante s’appelle `v2` |

> **La définition est la seule barrière**
> Une route lit avec la clé service_role, qui passe outre les règles RLS. Ce qu’elle rend est donc exactement ce que la définition déclare : la table, ses colonnes (`fields`), ses filtres, son filtre fixe (`where`). Publie des colonnes choisies plutôt que la table entière.

## Le fichier de définition

Chaque version est un fichier `poad/api/<version>.json`, rangé dans git avec le projet. `poad/api/v1.json` est servi à `/api/v1/…`. L’écran Routes (section API du menu) l’écrit pour toi ; tu peux aussi le modifier à la main, l’engine le relit.

```json
{
  "title": "Référentiel des régions",
  "routes": [
    {
      "method": "GET",
      "path": "/regions",
      "summary": "Liste des régions",
      "tag": "Régions",
      "source": { "type": "table", "name": "regions" },
      "fields": ["code", "nom", "population"],
      "filters": ["code", "nom"],
      "order": ["nom"],
      "limit": 50
    },
    {
      "method": "GET",
      "path": "/regions/{code}",
      "summary": "Une région",
      "tag": "Régions",
      "source": { "type": "table", "name": "regions", "by": "code" },
      "fields": ["code", "nom", "population"]
    },
    {
      "method": "POST",
      "path": "/commandes",
      "summary": "Créer une commande",
      "tag": "Commandes",
      "source": { "type": "function", "name": "creer-commande" },
      "scopes": ["commandes"],
      "params": [{ "name": "produit", "in": "body", "type": "string", "required": true }]
    }
  ]
}
```

Une définition qui a un problème n’est jamais enregistrée par la console : le service la vérifie d’abord, et chaque problème s’affiche sous le champ concerné. Un fichier modifié à la main qui a un problème n’est plus servi tant qu’il reste : l’écran Routes le signale en tête de la version.

| Clé d’une route | Ce qu’elle règle |
| --- | --- |
| `method`, `path` | L’appel. Un paramètre du chemin s’écrit `{nom}`. |
| `summary`, `description`, `tag` | Ce que montre la documentation ; `tag` regroupe les routes. |
| `source` | Ce que la route sert : voir « Les cinq sources ». |
| `fields`, `filters`, `where`, `order`, `limit`, `maxLimit` | Pour une table ou une vue : colonnes rendues, filtres offerts, filtre fixe, tri, taille des pages. |
| `params` | Pour une requête, une fonction ou un flow : les paramètres attendus, vérifiés avant l’appel. |
| `public`, `scopes` | Qui peut appeler : tout le monde, ou les consommateurs qui ont un des scopes. |

## Les cinq sources

| Source | Méthodes | Ce que fait la route |
| --- | --- | --- |
| `table` | GET | Lit une table : une liste paginée (`?limit=`, `?offset=`), ou une seule ligne avec `"by"`. |
| `view` | GET | Lit une vue, de la même façon. |
| `query` | GET, POST | Exécute une requête nommée de `poad/queries`, avec les paramètres déclarés. |
| `function` | toutes | Appelle une fonction du projet : c’est par elle que passe toute écriture. |
| `flow` | POST | Lance un flow et rend aussitôt l’identifiant de l’exécution ; son état se lit ensuite à `/_runs/<identifiant>`. |

Sur une liste, le consommateur filtre sur les colonnes de `filters` : `?nom=Bretagne`, ou `?population.gte=1000000`. Le filtre fixe `where` s’applique toujours, et il peut dépendre du consommateur : chacun ne voit alors que ses lignes.

```json
"source": { "type": "table", "name": "commandes" },
"where": { "client": "{{ consumer.name }}", "region": "{{ consumer.meta.region }}" }
```

`{{ consumer.name }}` est le nom du consommateur, `{{ consumer.meta.region }}` une information rangée sur sa fiche. Si le consommateur n’a pas cette information, l’appel est refusé : il ne devient jamais une lecture sans filtre.

> **Dans une fonction, vérifie d’où vient l’appel**
> Une fonction appelée par l’API publiée reçoit le nom du consommateur dans l’en-tête `x-poad-consumer`. N’importe qui peut poser cet en-tête en appelant la fonction directement : ne fais confiance à l’en-tête `x-poad-consumer` que si `caller(request)?.role === 'service_role'`.

```typescript
import { caller } from '@poadio/functions';

const parApi = caller(request)?.role === 'service_role';
const consommateur = parApi ? request.headers.get('x-poad-consumer') : null;
if (!consommateur) return Response.json({ error: 'réservé à l’API publiée' }, { status: 403 });
```

## Consommateurs, clés et limites

Un consommateur est un tiers à qui tu ouvres l’API. Dans **API › Consommateurs**, tu lui donnes un nom, des scopes, un débit par minute et, si tu le veux, un quota par jour et la liste des adresses d’où ses clés sont acceptées. Les consommateurs et leurs clés vivent dans la base, pas dans git.

**1. Créer le consommateur**  
Son nom ne change plus ensuite. Ses scopes ouvrent les routes qui en exigent un ; une route sans scope accepte toute clé valide.

**2. Créer une clé**  
Elle n’est affichée qu’une fois : copie-la tout de suite. Le projet n’en garde que l’empreinte, personne ne peut la relire.

**3. La remettre**  
Par un canal sûr. Le consommateur l’envoie dans l’en-tête `Authorization`, jamais dans l’adresse.

```bash
curl -H 'Authorization: Bearer <clé>' https://<adresse du projet>/api/v1/regions
```

| Limite | Ce qui se passe quand elle est atteinte |
| --- | --- |
| Débit par minute | Réponse 429 ; l’en-tête `Retry-After` dit dans combien de secondes réessayer. |
| Quota par jour | Réponse 429 jusqu’à minuit UTC. |
| Scope manquant | Réponse 403 : la clé est valide mais n’ouvre pas cette route. |
| Consommateur désactivé, clé révoquée | Réponse 403 ou 401. Une clé révoquée ne se rétablit pas : on en crée une autre. |
| Adresse non autorisée | Réponse 403 (`ip_not_allowed`) : l’appel vient d’une adresse hors des listes du projet ou du consommateur. |

> **Une clé par usage**
> Un consommateur peut avoir plusieurs clés : une pour la production, une pour ses essais. Pour en changer sans coupure, crée la nouvelle, laisse-lui le temps de la mettre en place, puis révoque l’ancienne.

Les consommateurs et leurs droits (scopes, débit, quota, adresses, `meta`, actif ou non) sont rangés dans `poad/api/consumers.json`, versionné dans git avec les définitions. Chaque changement fait dans la console réécrit ce fichier ; un fichier changé (git checkout, `poad pull`, déploiement) est appliqué au projet en quelques secondes.

```json
{
  "version": 1,
  "consumers": {
    "acme": {
      "description": "Partenaire Acme",
      "scopes": [
        "referentiel"
      ],
      "rate_per_minute": 60,
      "daily_quota": null,
      "enabled": true,
      "meta": {
        "region": "84"
      },
      "ip_allow": []
    }
  }
}
```

> **Jamais de clé dans le fichier**
> Les clés restent propres à chaque environnement : crée-les dans la console de chacun. Un consommateur retiré du fichier est désactivé, pas supprimé : ses clés reviennent avec lui.

L’écran Usage compte les appels et les erreurs par consommateur et par route. Chaque appel écrit aussi une ligne dans les journaux, sous le service `api`, avec les attributs `consumer` et `route` : l’écran Journaux filtre dessus.

## Accès à l’API

**API › Accès** règle l’API publiée pour tout le projet. Il écrit `poad/api/settings.json`, rangé dans git à côté des définitions ; tout y est facultatif, et l’engine l’applique en quelques secondes, sans redémarrage. Ces réglages valent pour les routes et la documentation, jamais pour la console.

| Réglage | Ce qu’il fait |
| --- | --- |
| API activée | Désactivée, toutes les routes et la documentation répondent 503 (`api_disabled`), sans rien révoquer. |
| Documentation publique | Désactivée, `/docs` et `/openapi.json` demandent la clé d’un consommateur. |
| Débit | Le débit par défaut d’un nouveau consommateur, celui des routes publiques et de la documentation (par adresse), et le nombre d’appels refusés tolérés par adresse. |
| Adresses autorisées | Adresses ou plages CIDR. Dès qu’une adresse est autorisée, toute autre est refusée (403 `ip_not_allowed`) ; une adresse de la liste « jamais depuis » est refusée dans tous les cas. |
| Navigateurs (CORS) | Les origines des pages web qui peuvent appeler l’API depuis un navigateur. Vide : aucune. |
| Taille maximale du corps | Au-delà, l’appel reçoit 413. |

```json
{
  "default_rate_per_minute": 120,
  "ip_allow": ["192.0.2.0/24", "2001:db8::/32"],
  "cors_origins": ["https://app.example.com"]
}
```

> **Un fichier invalide ferme l’API**
> Si `settings.json`, modifié à la main, a un problème, l’API répond 503 tant qu’il reste : une liste d’adresses mal écrite ne doit pas ouvrir l’API à tous. L’écran Réglages montre le problème et le corrige.

> **CORS : seulement pour un navigateur**
> Un appel de serveur à serveur n’a pas besoin de CORS. N’ajoute une origine que si la page web d’un partenaire appelle l’API depuis le navigateur de ses visiteurs ; la clé qu’elle utilise est alors visible de tous : donne-lui peu de droits.

Un appel dont le jeton vient d’une autre branche reçoit `401 { error: { code: "token_other_branch" } }` (voir [Sessions et branches](https://docs.poad.io/0.93/fr/authentification/)).

## La documentation publique

Chaque version publie sa documentation, sans clé : elle ne montre que ce que la définition déclare. C’est l’adresse à donner à un consommateur avec sa clé. L’écran Réglages peut la réserver aux porteurs d’une clé.

| Adresse | Ce qu’on y trouve |
| --- | --- |
| `/api/v1/docs` | La documentation à lire dans un navigateur, où chaque route s’essaie avec une clé. |
| `/api/v1/openapi.json` | La description OpenAPI 3.1, pour générer un client ou l’importer dans un outil. |

Les résumés, les descriptions et les étiquettes des routes font la qualité de cette documentation (`/api/v1/docs`) : écris-les pour quelqu’un qui ne connaît pas ton projet.

> **Changer sans casser**
> Une fois une version remise à des consommateurs, n’en retire pas de route et n’en change pas la forme. Crée la version suivante dans l’écran Routes (elle peut reprendre les routes de la précédente), et laisse l’ancienne servir le temps qu’ils migrent.

## Dans la console

- API › Routes
- API › Consommateurs
- API › Usage
- API › Accès
- Automatisation › Fonctions
- Livraison › Journaux
