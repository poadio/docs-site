# Fonctions

> Une fonction est un petit programme TypeScript que l’engine exécute pour toi, à une adresse du projet. C’est là que va ce qui ne peut pas tourner dans le navigateur : un secret, un appel à un autre service, une règle métier.

*Un fichier dans ton projet devient une adresse. Enregistrer suffit : la fonction est rechargée en moins d’une seconde.*

- poad.fn('hello') — depuis l’application
- /functions/v1/hello — jeton vérifié
- index.ts — ton code
- Réponse — et ses journaux

## Écrire une fonction

`poad functions new hello` crée `poad/functions/hello/index.ts`. L’écran Fonctions fait la même chose, avec un éditeur et un bouton pour l’appeler.

```typescript
import { poadFromRequest, type PoadEnv } from '@poadio/functions';

export default {
  async fetch(request: Request, env: PoadEnv): Promise<Response> {
    const poad = poadFromRequest(request, env);   // agit au nom de l'appelant
    const { data } = await poad.from('notes').find({ limit: 5 });
    return Response.json({ notes: data });
  },
};
```

`poadFromRequest` rend un client qui porte le jeton de l’appelant : ses politiques RLS s’appliquent, exactement comme dans son navigateur.

Le client lit avec `poad.from('t').select('a, b, relation(c)').where({ … }).order('a').limit(n)`, ou `find({ select, where, order, limit })`, la même lecture en un objet : voir [Base de données](https://docs.poad.io/0.93/fr/base-de-donnees/), qui donne aussi les équivalents de supabase-js. Dans l’éditeur de la console (Fonctions, Appelables), les tables du projet sont typées : une colonne ou une relation inconnue, ou un filtre de supabase-js comme `.eq()`, est souligné avant l’exécution.

Dans ton propre éditeur, déclare les types de la base une fois dans `poad/functions` :

```typescript
// poad/functions/project.d.ts
import type { Database } from '../types';   // poad/types, tenu à jour par l'engine

declare module '@poadio/functions' {
  interface PoadProject { db: Database }
}
```

### Référence du client

Le client rendu par `poadFromRequest` et `poadAdmin` est celui de `@poadio/client-js`. Chaque appel rend `{ data, error }` et ne lève jamais d’exception : teste `error`. Il n’y a ni `select()`, ni `eq()`, ni `insert()` : une lecture est un seul objet d’options.

| Méthode | Ce qu’elle fait | Rend (`data`) |
| --- | --- | --- |
| `from(t).select('a, b, rel(c)').where(…)`, `from(t).find({ select, where, include, order, limit, offset })` | Lit des lignes, sous le RLS de l’appelant. | les lignes |
| `from(t).findOne({ where, … })` | Lit une ligne (la première). | la ligne ou `null` |
| `from(t).get(clé)` | Lit une ligne par sa clé primaire. | la ligne (404 si absente) |
| `from(t).count({ where })` | Compte les lignes. | un nombre |
| `from(t).create(valeurs, { returning })` | Insère une ligne ou une liste. | `{ count }`, ou les lignes avec `returning: true` |
| `from(t).upsert(valeurs, { onConflict, ignoreDuplicates, returning })` | Insère ou met à jour (clé primaire par défaut). | idem |
| `from(t).update({ where, set, returning })` | Modifie les lignes visées ; `where` est obligatoire. | idem |
| `from(t).destroy({ where, returning })` | Supprime les lignes visées ; `where` est obligatoire. | idem |
| `rpc(fonction, args)` | Appelle une fonction SQL exposée. | son résultat |
| `fn(nom, params)` | Appelle une autre fonction du projet. | sa réponse |
| `call('espace.nom', args)` | Appelle une fonction appelable. | son résultat |

```typescript
const { data: ouverts } = await poad.from('tickets').find({ select: ['id', 'sujet'], where: { statut: 'ouvert' }, order: [['ouvert_le', 'desc']], limit: 50 });
const { data: n } = await poad.from('tickets').count({ where: { statut: 'ouvert' } });
const { data: cree, error } = await poad.from('tickets').create({ sujet: 'Imprimante' }, { returning: true });
await poad.from('tickets').update({ where: { id: 3 }, set: { statut: 'résolu' } });
await poad.from('tickets').destroy({ where: { statut: 'fermé' } });
```

## L’appeler

```typescript
const { data, error } = await poad.fn<{ notes: Note[] }>('hello', { prefixe: 'Bon' });
```

Les paramètres partent en JSON. `poad.fn(nom, params, { method: 'GET' })` les met dans l’adresse. Une erreur de la fonction revient dans `error`, avec son statut.

## Savoir qui appelle

```typescript
import { caller } from '@poadio/functions';

const qui = caller(request);     // { id, email, role, claims } ou null
if (!qui?.id) return Response.json({ error: 'connexion requise' }, { status: 401 });
```

Le jeton est vérifié avant que la requête n’atteigne ton code. Une fonction ouverte à tous, sans jeton, le déclare dans son `function.json`.

## Réglages d’une fonction

Dans l’écran Fonctions, le bouton « Réglages » écrit ce fichier pour toi. Le même écran ouvre chaque fichier de la fonction dans un onglet, en crée d’autres (« + Fichier », par exemple `lib/outils.ts`, importé par chemin relatif) et supprime un fichier ou la fonction entière.

```json
{
  "verify_jwt": true,
  "service_role": false,
  "methods": ["GET", "POST"],
  "description": "Statistiques de la page d'accueil"
}
```

| Clé | Effet |
| --- | --- |
| `verify_jwt` | `false` : la fonction répond sans jeton. À réserver à ce qui est vraiment public. |
| `service_role` | `true` : la fonction reçoit la clé du projet et peut tout faire, avec `poadAdmin(env)`. |
| `methods` | Les méthodes HTTP acceptées. |
| `compatibility_flags` | `["nodejs_compat"]` : les modules de Node.js (`node:buffer`, `Buffer`, `node:crypto`…), comme le même drapeau chez Cloudflare. |

> **poadAdmin contourne toutes les règles**
> Avec `poadAdmin(env)`, c’est ta fonction qui décide de ce que l’appelant a le droit de faire. Vérifie-le avant d’agir.

## Code commun

Ce que plusieurs fonctions partagent va dans `poad/functions/_shared/` : chaque fonction l’importe par chemin relatif, comme dans Supabase. Le dossier n’est pas une fonction : il n’a pas d’adresse.

```typescript
export const formatPrix = (n: number): string =>
  new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(n);
```

```typescript
import { formatPrix } from '../_shared/prix.ts';

export default {
  async fetch(): Promise<Response> {
    return Response.json({ total: formatPrix(42) });
  },
};
```

- Dans l’écran Fonctions, l’entrée « Code commun » ouvre les fichiers de `_shared` dans des onglets (arborescence s’il y a des sous-dossiers) : « + Fichier », « Renommer », « Supprimer ». L’en-tête dit quelles fonctions importent le fichier ouvert (« Utilisé par »).
- Enregistrer un fichier de `_shared` reconstruit toutes les fonctions qui l’importent, directement ou par un autre fichier commun ; la console les nomme (« 2 fonctions reconstruites ») et signale celles qui ne se construisent plus.
- Dans l’éditeur d’une fonction, `../_shared/…` est résolu : complétion, types, et Cmd/Ctrl + clic (ou F12) ouvre le fichier commun.
- Le middleware `_middleware.ts`, s’il existe, a aussi son entrée « Middleware ».
- Comme le reste de `poad/`, ces fichiers sont versionnés : un enregistrement depuis la console devient un commit (« Code commun : modifié »), en local comme sur poad.io.
- Journaux : `poad logs functions event=functions_shared_saved` (fichier, fonctions reconstruites, jamais le contenu). Assistant et MCP : outil `function_shared`.

## Fonctions appelables

Une fonction appelable est une fonction serveur typée qu’on appelle **par son nom** (`espace.nom`) depuis une application, une fonction, un flow, le MCP ou le CLI. Les arguments sont validés, le rôle de l’appelant contrôlé, et les clés des connexions ne quittent jamais le serveur. Un fichier `poad/functions/_callable/<espace>.ts` = un espace ; chaque export `callable({ … })` = un appelable.

```typescript
import { callable, t, CallableError } from '@poadio/functions';

export const prochainsDeparts = callable({
  description: 'Prochains départs d’une gare (code UIC)',
  args: t.object({ uic: t.string({ pattern: '^[0-9]{8}$' }), nombre: t.integer({ min: 1, max: 20 }).default(8) }),
  connections: ['sncf'],            // la seule connexion visible dans env
  errors: { gare_inconnue: 'Gare inconnue' },
  cache: { ttl: '30s' },            // par utilisateur ; { scope: 'public' } à écrire
  rate: '30/min',
  async handler({ uic, nombre }, { env }) {
    const res = await env.SNCF.fetch(`/coverage/sncf/stop_areas/stop_area:SNCF:${uic}/departures?count=${nombre}`);
    if (res.status === 404) throw new CallableError('gare_inconnue');
    return (await res.json()).departures;
  },
});
```

- `args` : le validateur `t` de poad, ou tout validateur Standard Schema (zod, valibot…). Un argument invalide répond `invalid_args` avec son `path`.
- `roles` : `authenticated` par défaut ; `anon` seulement s’il est écrit ; `service_role` est signalé dans la console. `ctx.poad` agit au nom de l’appelant : le RLS s’applique.
- `connections` : seules les connexions déclarées existent dans `env`, et passent par la sortie de l’engine.
- `cache` et `rate` : gardés dans Valkey. Le cache est par utilisateur sauf `scope: 'public'`.
- `errors` : tes codes d’erreur ; un code non déclaré devient `callable_error` et sa pile part au puits de logs, jamais vers l’appelant.
- `expose` : fermer une voie, par exemple `{ front: false }` pour un appelable réservé au serveur.

### Appeler

```typescript
const departs = await call('trains.prochainsDeparts', { uic: '87686006' });
```

Sans code : l’action `{ "call": "trains.prochainsDeparts", "args": { … } }`, ou un store de source `call`.

```json
{
  "type": "call",
  "call": "trains.prochainsDeparts",
  "params": {
    "uic": "{{ trigger.body.uic }}"
  }
}
```

Une étape `call` s’exécute au nom de l’utilisateur qui a lancé le flow ; sans lanceur (planification, webhook), en `service_role`, qui doit alors figurer dans `roles`. L’éditeur de flows avertit à l’enregistrement (appelable absent, fermé, paramètre inconnu).

```typescript
import { prochainsDeparts } from '../_callable/trains.ts';

export default {
  async fetch(request: Request, env: object) {
    return Response.json(await prochainsDeparts({ uic: '87686006' }, { request, env }));
  },
};
```

```typescript
const { data, error } = await poad.call('trains.prochainsDeparts', { uic: '87686006' });
```

Un appel dont le jeton vient d’une autre branche reçoit `401 { error: { code: "token_other_branch" } }` (voir [Sessions et branches](https://docs.poad.io/0.93/fr/authentification/)).

```shell
poad callable ls
poad callable call trains.prochainsDeparts '{"uic":"87686006"}' --as alice@exemple.fr
poad callable types out=src/types/poad-callables.ts
poad logs callable=trains.prochainsDeparts
```

```typescript
import { test, call, mock, expect } from '@poadio/test';

test('départs', async () => {
  mock({ connection: 'sncf' }, { json: { departures: [] } });
  expect(await call('trains.prochainsDeparts', { uic: '87686006' }, { as: 'authenticated' })).toEqual([]);
});
```

- Console : Fonctions › **Appelables** : liste, **Essayer** avec « Voir comme » (un utilisateur, anonyme, service_role), code, « Appeler » (le code à copier pour chaque endroit) et « Utilisé par ».
- MCP (jeton de développement) : `callable_list`, `callable_call`, `callable_file`, ressource `poad://callables/types.d.ts`.
- Middleware : il passe avant chaque appel avec `ctx.callable` ; un fichier s’en retire par `export const config = { middleware: false }`.
- Journaux : une ligne `callable_call` par appel (appelable, voie, statut, durée, cache, rôle), **jamais** d’argument ni de résultat ; `poad logs callable=trains.prochainsDeparts`. Côté application, `app_call`.

## Paquets npm et WebAssembly

Une fonction importe un paquet npm installé dans `poad/functions`, comme un Worker de Cloudflare importe ceux de son projet. Le paquet est choisi comme chez Cloudflare : conditions d’export `workerd`, `worker` puis `browser`, sous-chemins compris.

```bash
cd poad/functions
npm install jpeg-js
```

Un paquet absent met la fonction en erreur, avec son nom et la commande à lancer. Un paquet qui se sert de Node.js (`Buffer`, `require('buffer')`) demande `"compatibility_flags": ["nodejs_compat"]` dans `function.json`.

Un fichier `.wasm` importé devient un `WebAssembly.Module`, à instancier par le code, exactement comme chez Cloudflare. Le module est déclaré à l’avance, jamais compilé pendant l’appel.

```typescript
import mod from './add.wasm';

export default {
  async fetch(): Promise<Response> {
    const instance = await WebAssembly.instantiate(mod);
    return Response.json({ sum: instance.exports.add(2, 3) });
  },
};
```

| Fichier importé | Ce que reçoit le code |
| --- | --- |
| `.wasm` | un `WebAssembly.Module` |
| `.bin` | un `ArrayBuffer` |
| `.txt`, `.html`, `.sql` | le texte du fichier |

> **Le même code chez Cloudflare**
> Une fonction qui n’importe pas `@poadio/functions` tourne telle quelle dans un Worker de Cloudflare, et inversement. Seuls `env.POAD_*` et le module `@poadio/functions` sont propres à poad.

> **Sur poad.io**
> Commite `poad/functions/package.json` et `package-lock.json` ; `node_modules` ne va jamais dans git. Au déploiement, poad.io installe lui-même les paquets depuis le `package-lock.json` du commit, et seuls les fichiers que tes fonctions importent partent. En local, rien ne change : les fonctions lisent le `node_modules` de ton poste.

### Dépendances au déploiement

- Installation exacte du lockfile (`npm ci`), sans scripts d’installation ; les dépendances de développement sont exclues.
- Un lockfile inchangé ne réinstalle rien : l’installation est gardée en cache selon son empreinte.
- Seuls les paquets du registre npm public (`registry.npmjs.org`, avec leur empreinte d’intégrité) : pas de dépendance git, fichier ou lien.
- Le contenu déployé, paquets compris, tient en 900 Ko compressés.

Si l’installation échoue, le déploiement est refusé et l’environnement garde son commit :

| Code | Ce qu’il faut faire |
| --- | --- |
| `functions_lockfile_missing` | `package.json` a des `dependencies` mais pas de lockfile : `cd poad/functions && npm install`, puis commite `package-lock.json`. |
| `functions_lockfile_invalid` | Un paquet vient d’ailleurs que du registre public, un lien, ou un lockfile trop ancien (version 1) : réinstalle avec un npm récent. |
| `functions_deps_failed` | `npm ci` a échoué : lockfile désaccordé de `package.json`, paquet introuvable ou délai dépassé. Relance `npm install` et commite le lockfile. |
| `functions_deps_missing` | Avertissement : une fonction importe un paquet absent du lockfile. Le déploiement passe, la fonction sera en erreur. |

Journaux : `poad logs deploy`, ligne « functions dependencies installed » (paquets, fichiers, cache utilisé ou non).

## Mémoire d’une fonction

Chaque fonction tourne dans son propre processus, avec sa propre mémoire : environ un huitième de la mémoire du projet, 2 Go au plus. Une fonction qui la dépasse est arrêtée seule ; les autres continuent, et elle repart d’elle-même.

- L’appel en cours reçoit `503` avec le code `function_memory_limit`, le nom de la fonction et sa limite.
- Le journal a une ligne `function_memory_limit` avec la fonction et le numéro de la demande : `poad logs functions`.
- Une grosse réponse se lit par morceaux (`response.body`) ou page par page, pas d’un bloc avec `response.json()`.

Un dossier qui n’a encore que `function.json` est « sans code », pas en erreur : il répond `503 function_pending` jusqu’à l’arrivée de `index.ts`.

## Variables et journaux

- Les variables du projet arrivent dans `env` : `env.API_URL`.
- `console.log` écrit dans les journaux du projet, avec le nom de la fonction.
- Une fonction qui ne se construit pas est signalée dans l’écran Fonctions, avec l’erreur.

## Dans la console

- Automatisation › Fonctions
- Livraison › Journaux
