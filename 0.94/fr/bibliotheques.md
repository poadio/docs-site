# Bibliothèques

> Les paquets @poadio/* pour écrire le front de ton application, et l’engine minimal que demande chaque version.

Pour l’interface : `@poadio/ui-core` (styles) et un rendu, `@poadio/ui-react`, `@poadio/ui-vue`, `@poadio/ui-angular` ou `@poadio/ui-elements` (composants web). Les composants liés lisent les données par `@poadio/data`, déjà inclus dans chaque rendu. Détail par framework sur [ui.poad.io › Installation](https://ui.poad.io/fr/installation/).

## Installer

```bash
# ou ui-vue, ui-angular, ui-elements à la place de ui-react
npm i @poadio/client-js @poadio/ui-core @poadio/ui-react
```

## Les styles

Une seule ligne pour démarrer : `styles/all.css` rassemble les jetons, la base et la feuille de chaque composant. Elle remplace tous les imports un à un.

```css
/* Feuille globale de l’application : tout en une ligne */
@import '@poadio/ui-core/styles/all.css';
```

Pour alléger ensuite, importez à la place `tokens.css`, `base.css`, puis la feuille de chaque composant employé (`button.css`, `table.css`…). Avec Angular, seuls `tokens.css` et `base.css` sont à importer : la feuille de chaque composant est incluse à la construction.

## Déclarer les stores

Un store garde les lignes d’une table et les donne aux composants. Tous se déclarent en une fois : la clé est le nom du store, et sa table si rien d’autre n’est écrit.

```typescript
import { createClient } from '@poadio/client-js';
import { storeManager } from '@poadio/data';

const poad = createClient(url, anonKey);

export const stores = storeManager.connect(poad).define({
  chantiers: { order: ['nom'], pageSize: 20 },
  chantier: { table: 'chantiers', key: 42, version: 'version' },   // une fiche de la même table
  taches: { parent: { store: 'chantier', column: 'chantier_id' } },
  filtres: { data: { statut: 'en_cours' } },   // données locales
});
```

Le reste se fait par `stores.` : `stores.chantier.set('nom', 'Pont neuf')`, `await stores.chantier.save()`. Garde ce que `define` rend : il contient tes stores, et rien d’autre. Les actions sur l’ensemble restent sur `storeManager`, comme `storeManager.saveAll()`.

- La clé sert partout : `stores.chantier`, les liaisons `{ store: 'chantier', field: 'nom' }`.
- Une autre source que la table : `view`, `rpc`, `fn`, `room` ou `data`.
- `parent` et `dependsOn` prennent une clé du même objet, ou le store lui-même quand il vient d’ailleurs.
- `row: {} as Chantier` donne à TypeScript le type des lignes.

C’est la même description que celle du **designer** de la console, où un store se pose à l’écran et se lie par `{{ chantier.nom }}`. Demande `@poadio/data` 0.2.75 ou plus. Tout le reste est sur [ui.poad.io](https://ui.poad.io).

## Version de l’engine

Une bibliothèque récente peut appeler une route qu’un engine ancien ne sert pas. Le composant affiche alors « Engine X ou plus requis », et la console du navigateur le dit aussi. Aujourd’hui, `@poadio/data` 0.2.76 demande **l’engine 0.93.129 ou plus**.

### Par paquet

Chaque paquet suit la version de `@poadio/data` qu’il embarque.

| Paquet | Versions | @poadio/data | Engine minimal |
| --- | --- | --- | --- |
| `@poadio/ui-core` | 0.9.70 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/ui-core` | 0.9.69 | `^0.2.53` | 0.93.123 |
| `@poadio/ui-react` | 0.9.40 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/ui-react` | 0.9.39 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-react` | 0.9.37 → 0.9.38 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-react` | 0.9.5 → 0.9.36 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-vue` | 0.10.42 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/ui-vue` | 0.10.41 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-vue` | 0.10.39 → 0.10.40 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-vue` | 0.10.4 → 0.10.38 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-elements` | 0.9.45 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/ui-elements` | 0.9.42 → 0.9.44 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-elements` | 0.9.40 → 0.9.41 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-elements` | 0.9.5 → 0.9.39 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-angular` | 0.22.57 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/ui-angular` | 0.22.56 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-angular` | 0.22.54 → 0.22.55 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-angular` | 0.22.6 → 0.22.53 | `^0.2.9` | 0.38.0 |
| `@poadio/app-core` | 0.7.97 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/app-core` | 0.7.92 → 0.7.96 | `^0.2.48` | 0.93.123 |
| `@poadio/app-core` | 0.7.90 → 0.7.91 | `^0.2.46` | 0.93.121 |
| `@poadio/app-core` | 0.7.85 → 0.7.89 | `^0.2.44` | 0.93.93 |
| `@poadio/app-core` | 0.5.0 → 0.7.84 | `^0.2.1` | 0.38.0 |
| `@poadio/app-vue` | 0.7.114 et plus | `^0.2.54` | 0.93.129 |
| `@poadio/app-vue` | 0.7.109 → 0.7.113 | `^0.2.48` | 0.93.123 |
| `@poadio/app-vue` | 0.7.107 → 0.7.108 | `^0.2.46` | 0.93.121 |
| `@poadio/app-vue` | 0.7.102 → 0.7.106 | `^0.2.43` | 0.93.93 |
| `@poadio/app-vue` | 0.5.0 → 0.7.101 | `^0.2.1` | 0.38.0 |

### Ce qui l’exige

Les routes de l’engine dont se sert `@poadio/data`, et depuis quelle version.

| @poadio/data | Engine minimal | Ce qui l’exige |
| --- | --- | --- |
| ≥ 0.2.54 | 0.93.129 | Fiche et lignes liées en un seul lot : `POST /rest/v1/_batch (refs : clé d'une ligne créée dans le même lot)` |
| ≥ 0.2.48 | 0.93.123 | Chargement d'une carte (geo : points de l'emprise, grappes du serveur) : `POST /rest/v1/<table>/geo` `POST /rest/v1/rpc/<fonction>/geo` |
| ≥ 0.2.46 | 0.93.121 | Calculs des liaisons (calc : KPI, graphiques) : `POST /rest/v1/<table>/calc` `POST /rest/v1/rpc/<fonction>/calc` |
| ≥ 0.2.43 | 0.93.93 | Fonctions appelables (store « call ») : `POST /functions/v1/_call/<espace>.<nom>` |
| ≥ 0.2.0 | 0.38.0 | Écritures en lot (une transaction) : `POST /rest/v1/_batch` |

Mettre l’engine à jour : dans la console, **Environnements › Mettre à jour** (ou `poad cloud upgrade`) pour un projet hébergé ; `poad upgrade` en local.

> Ces tableaux sont tenus à jour à chaque publication de la doc, depuis les paquets publiés sur npm.
