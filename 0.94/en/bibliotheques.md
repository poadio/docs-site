# Libraries

> The @poadio/* packages to write your application’s front end, and the minimum engine each version needs.

For the interface: `@poadio/ui-core` (styles) and a renderer, `@poadio/ui-react`, `@poadio/ui-vue`, `@poadio/ui-angular` or `@poadio/ui-elements` (web components). Bound components read data through `@poadio/data`, already included in each renderer. Details per framework on [ui.poad.io › Installation](https://ui.poad.io/en/installation/).

## Install

```bash
# or ui-vue, ui-angular, ui-elements instead of ui-react
npm i @poadio/client-js @poadio/ui-core @poadio/ui-react
```

## Styles

One line to start: `styles/all.css` gathers the tokens, the base and every component’s sheet. It replaces all the one-by-one imports.

```css
/* Global stylesheet of the application: everything in one line */
@import '@poadio/ui-core/styles/all.css';
```

To lighten later, import instead `tokens.css`, `base.css`, then the sheet of each component in use (`button.css`, `table.css`…). With Angular, only `tokens.css` and `base.css` need importing: each component’s sheet is bundled at build time.

## Declaring the stores

A store holds the rows of a table and gives them to the components. They are all declared at once: the key is the name of the store, and its table unless another one is written.

```typescript
import { createClient } from '@poadio/client-js';
import { storeManager } from '@poadio/data';

const poad = createClient(url, anonKey);

export const stores = storeManager.connect(poad).define({
  chantiers: { order: ['nom'], pageSize: 20 },
  chantier: { table: 'chantiers', key: 42, version: 'version' },   // one record of the same table
  taches: { parent: { store: 'chantier', column: 'chantier_id' } },
  filtres: { data: { statut: 'en_cours' } },   // local data
});
```

Everything else goes through `stores.`: `stores.chantier.set('nom', 'Pont neuf')`, `await stores.chantier.save()`. Keep what `define` returns: it holds your stores, and nothing else. Actions on all of them stay on `storeManager`, such as `storeManager.saveAll()`.

- The key is used everywhere: `stores.chantier`, the bindings `{ store: 'chantier', field: 'nom' }`.
- A source other than a table: `view`, `rpc`, `fn`, `room` or `data`.
- `parent` and `dependsOn` take a key of the same object, or the store itself when it comes from elsewhere.
- `row: {} as Chantier` gives TypeScript the type of the rows.

It is the same description as in the console **designer**, where a store is placed on screen and bound with `{{ chantier.nom }}`. Requires `@poadio/data` 0.2.75 or later. Everything else is on [ui.poad.io](https://ui.poad.io).

## Engine version

A recent library may call a route that an older engine does not serve. The component then shows “Engine X or later required”, and the browser console says so too. Today, `@poadio/data` 0.2.75 needs **engine 0.93.129 or later**.

### By package

Each package follows the `@poadio/data` version it ships with.

| Package | Versions | @poadio/data | Minimum engine |
| --- | --- | --- | --- |
| `@poadio/ui-core` | 0.9.70 and later | `^0.2.54` | 0.93.129 |
| `@poadio/ui-core` | 0.9.69 | `^0.2.53` | 0.93.123 |
| `@poadio/ui-react` | 0.9.40 and later | `^0.2.54` | 0.93.129 |
| `@poadio/ui-react` | 0.9.39 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-react` | 0.9.37 → 0.9.38 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-react` | 0.9.5 → 0.9.36 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-vue` | 0.10.42 and later | `^0.2.54` | 0.93.129 |
| `@poadio/ui-vue` | 0.10.41 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-vue` | 0.10.39 → 0.10.40 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-vue` | 0.10.4 → 0.10.38 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-elements` | 0.9.45 and later | `^0.2.54` | 0.93.129 |
| `@poadio/ui-elements` | 0.9.42 → 0.9.44 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-elements` | 0.9.40 → 0.9.41 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-elements` | 0.9.5 → 0.9.39 | `^0.2.9` | 0.38.0 |
| `@poadio/ui-angular` | 0.22.57 and later | `^0.2.54` | 0.93.129 |
| `@poadio/ui-angular` | 0.22.56 | `^0.2.48` | 0.93.123 |
| `@poadio/ui-angular` | 0.22.54 → 0.22.55 | `^0.2.46` | 0.93.121 |
| `@poadio/ui-angular` | 0.22.6 → 0.22.53 | `^0.2.9` | 0.38.0 |
| `@poadio/app-core` | 0.7.97 and later | `^0.2.54` | 0.93.129 |
| `@poadio/app-core` | 0.7.92 → 0.7.96 | `^0.2.48` | 0.93.123 |
| `@poadio/app-core` | 0.7.90 → 0.7.91 | `^0.2.46` | 0.93.121 |
| `@poadio/app-core` | 0.7.85 → 0.7.89 | `^0.2.44` | 0.93.93 |
| `@poadio/app-core` | 0.5.0 → 0.7.84 | `^0.2.1` | 0.38.0 |
| `@poadio/app-vue` | 0.7.114 and later | `^0.2.54` | 0.93.129 |
| `@poadio/app-vue` | 0.7.109 → 0.7.113 | `^0.2.48` | 0.93.123 |
| `@poadio/app-vue` | 0.7.107 → 0.7.108 | `^0.2.46` | 0.93.121 |
| `@poadio/app-vue` | 0.7.102 → 0.7.106 | `^0.2.43` | 0.93.93 |
| `@poadio/app-vue` | 0.5.0 → 0.7.101 | `^0.2.1` | 0.38.0 |

### What requires it

The engine routes `@poadio/data` uses, and since which version.

| @poadio/data | Minimum engine | Required by |
| --- | --- | --- |
| ≥ 0.2.54 | 0.93.129 | Record and linked rows in one batch : `POST /rest/v1/_batch (refs : clé d'une ligne créée dans le même lot)` |
| ≥ 0.2.48 | 0.93.123 | Map loading (geo: points in the extent, server clusters) : `POST /rest/v1/<table>/geo` `POST /rest/v1/rpc/<fonction>/geo` |
| ≥ 0.2.46 | 0.93.121 | Binding calculations (calc: KPI, charts) : `POST /rest/v1/<table>/calc` `POST /rest/v1/rpc/<fonction>/calc` |
| ≥ 0.2.43 | 0.93.93 | Callable functions ("call" store) : `POST /functions/v1/_call/<espace>.<nom>` |
| ≥ 0.2.0 | 0.38.0 | Batch writes (one transaction) : `POST /rest/v1/_batch` |

Upgrade the engine: in the console, **Environments › Update** (or `poad cloud upgrade`) for a hosted project; `poad upgrade` locally.

> These tables are kept up to date at each publication of the docs, from the packages published on npm.
