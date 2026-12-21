# Functions

> A function is a small TypeScript program that the engine runs for you, at an address of the project. It’s where everything that can’t run in the browser goes: a secret, a call to another service, a business rule.

*A file in your project becomes an address. Saving is enough: the function is reloaded in less than a second.*

- poad.fn('hello') — from the application
- /functions/v1/hello — token verified
- index.ts — your code
- Response — and its logs

## Writing a function

`poad functions new hello` creates `poad/functions/hello/index.ts`. The Functions screen does the same, with an editor and a button to call it.

```typescript
import { poadFromRequest, type PoadEnv } from '@poadio/functions';

export default {
  async fetch(request: Request, env: PoadEnv): Promise<Response> {
    const poad = poadFromRequest(request, env);   // acts on behalf of the caller
    const { data } = await poad.from('notes').find({ limit: 5 });
    return Response.json({ notes: data });
  },
};
```

`poadFromRequest` returns a client that carries the caller’s token: the caller’s RLS policies apply, exactly as in their browser.

The client reads with `poad.from('t').select('a, b, relation(c)').where({ … }).order('a').limit(n)`, or `find({ select, where, order, limit })`, the same read as one object: see [Database](https://docs.poad.io/0.93/en/base-de-donnees/), which also lists the supabase-js equivalents. In the console editor (Functions, Callables), the project’s tables are typed: an unknown column or relation, or a supabase-js filter such as `.eq()`, is underlined before running.

In your own editor, declare the database types once in `poad/functions`:

```typescript
// poad/functions/project.d.ts
import type { Database } from '../types';   // poad/types, kept up to date by the engine

declare module '@poadio/functions' {
  interface PoadProject { db: Database }
}
```

### Client reference

The client returned by `poadFromRequest` and `poadAdmin` is the `@poadio/client-js` one. Each call returns `{ data, error }` and never throws: test `error`. There is no `select()`, `eq()` or `insert()`: a read is a single options object.

| Method | What it does | Returns (`data`) |
| --- | --- | --- |
| `from(t).select('a, b, rel(c)').where(…)`, `from(t).find({ select, where, include, order, limit, offset })` | Reads rows, under the caller’s RLS. | the rows |
| `from(t).findOne({ where, … })` | Reads one row (the first). | the row or `null` |
| `from(t).get(key)` | Reads one row by its primary key. | the row (404 if missing) |
| `from(t).count({ where })` | Counts the rows. | a number |
| `from(t).create(values, { returning })` | Inserts one row or a list. | `{ count }`, or the rows with `returning: true` |
| `from(t).upsert(values, { onConflict, ignoreDuplicates, returning })` | Inserts or updates (primary key by default). | same |
| `from(t).update({ where, set, returning })` | Updates the targeted rows; `where` is required. | same |
| `from(t).destroy({ where, returning })` | Deletes the targeted rows; `where` is required. | same |
| `rpc(function, args)` | Calls an exposed SQL function. | its result |
| `fn(name, params)` | Calls another function of the project. | its response |
| `call('space.name', args)` | Calls a callable function. | its result |

```typescript
const { data: ouverts } = await poad.from('tickets').find({ select: ['id', 'sujet'], where: { statut: 'ouvert' }, order: [['ouvert_le', 'desc']], limit: 50 });
const { data: n } = await poad.from('tickets').count({ where: { statut: 'ouvert' } });
const { data: cree, error } = await poad.from('tickets').create({ sujet: 'Imprimante' }, { returning: true });
await poad.from('tickets').update({ where: { id: 3 }, set: { statut: 'résolu' } });
await poad.from('tickets').destroy({ where: { statut: 'fermé' } });
```

## Calling it

```typescript
const { data, error } = await poad.fn<{ notes: Note[] }>('hello', { prefixe: 'Bon' });
```

Parameters are sent as JSON. `poad.fn(nom, params, { method: 'GET' })` puts them in the address. An error from the function comes back in `error`, with its status.

## Knowing who is calling

```typescript
import { caller } from '@poadio/functions';

const qui = caller(request);     // { id, email, role, claims } or null
if (!qui?.id) return Response.json({ error: 'sign-in required' }, { status: 401 });
```

The token is verified before the request reaches your code. A function open to everyone, with no token, declares it in its `function.json`.

## Function settings

In the Functions screen, the “Settings” button writes this file for you. The same screen opens each file of the function in a tab, creates others (“+ File”, for example `lib/outils.ts`, imported by relative path) and deletes a file or the whole function.

```json
{
  "verify_jwt": true,
  "service_role": false,
  "methods": ["GET", "POST"],
  "description": "Home page statistics"
}
```

| Key | Effect |
| --- | --- |
| `verify_jwt` | `false`: the function responds without a token. Keep this for what is truly public. |
| `service_role` | `true`: the function receives the project key and can do anything, with `poadAdmin(env)`. |
| `methods` | The accepted HTTP methods. |
| `compatibility_flags` | `["nodejs_compat"]`: the Node.js modules (`node:buffer`, `Buffer`, `node:crypto`…), like the same flag on Cloudflare. |

> **poadAdmin bypasses every rule**
> With `poadAdmin(env)`, your function decides what the caller is allowed to do. Check it before acting.

## Shared code

What several functions share goes in `poad/functions/_shared/`: each function imports it by relative path, as in Supabase. The folder is not a function: it has no address.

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

- In the Functions screen, the “Shared code” entry opens the files of `_shared` in tabs (as a tree when there are subfolders): “+ File”, “Rename”, “Delete”. The header says which functions import the open file (“Used by”).
- Saving a file of `_shared` rebuilds every function that imports it, directly or through another shared file; the console names them (“2 functions rebuilt”) and flags those that no longer build.
- In a function’s editor, `../_shared/…` is resolved: completion, types, and Cmd/Ctrl + click (or F12) opens the shared file.
- The middleware `_middleware.ts`, when there is one, also has its “Middleware” entry.
- Like the rest of `poad/`, these files are versioned: a save from the console becomes a commit (“Code commun : modifié”), locally and on poad.io.
- Logs: `poad logs functions event=functions_shared_saved` (file, rebuilt functions, never the content). Assistant and MCP: the `function_shared` tool.

## Callable functions

A callable function is a typed server function called **by name** (`namespace.name`) from an app, a function, a flow, the MCP or the CLI. Arguments are validated, the caller’s role is checked, and connection keys never leave the server. One file `poad/functions/_callable/<namespace>.ts` = one namespace; each `callable({ … })` export = one callable.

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

- `args`: poad’s `t` validator, or any Standard Schema validator (zod, valibot…). An invalid argument answers `invalid_args` with its `path`.
- `roles`: `authenticated` by default; `anon` only when written; `service_role` is flagged in the console. `ctx.poad` acts as the caller: RLS applies.
- `connections`: only the declared connections exist in `env`, through the engine egress.
- `cache` and `rate`: kept in Valkey. The cache is per user unless `scope: 'public'`.
- `errors`: your error codes; an undeclared code becomes `callable_error` and its stack goes to the log sink, never to the caller.
- `expose`: close a path, for instance `{ front: false }` for a server-only callable.

### Calling

```typescript
const departs = await call('trains.prochainsDeparts', { uic: '87686006' });
```

No code: the action `{ "call": "trains.prochainsDeparts", "args": { … } }`, or a store with source `call`.

```json
{
  "type": "call",
  "call": "trains.prochainsDeparts",
  "params": {
    "uic": "{{ trigger.body.uic }}"
  }
}
```

A `call` step runs as the user who launched the flow; without one (schedule, webhook), as `service_role`, which must then be in `roles`. The flow editor warns on save (missing callable, closed path, unknown parameter).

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

A call whose token comes from another branch gets `401 { error: { code: "token_other_branch" } }` (see [Sessions and branches](https://docs.poad.io/0.93/en/authentification/)).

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

- Console: Functions › **Callables**: list, **Try** with “View as” (a user, anonymous, service_role), code, “Call” (the code to copy for each place) and “Used by”.
- MCP (development token): `callable_list`, `callable_call`, `callable_file`, resource `poad://callables/types.d.ts`.
- Middleware: it runs before each call with `ctx.callable`; a file opts out with `export const config = { middleware: false }`.
- Logs: one `callable_call` line per call (callable, path, status, duration, cache, role), **never** an argument or a result; `poad logs callable=trains.prochainsDeparts`. On the app side, `app_call`.

## npm packages and WebAssembly

A function imports an npm package installed in `poad/functions`, just as a Cloudflare Worker imports the ones in its project. The package is resolved as on Cloudflare: export conditions `workerd`, `worker` then `browser`, subpaths included.

```bash
cd poad/functions
npm install jpeg-js
```

A missing package puts the function in error, with its name and the command to run. A package that uses Node.js (`Buffer`, `require('buffer')`) requires `"compatibility_flags": ["nodejs_compat"]` in `function.json`.

An imported `.wasm` file becomes a `WebAssembly.Module`, to be instantiated by the code, exactly as on Cloudflare. The module is declared in advance, never compiled during the call.

```typescript
import mod from './add.wasm';

export default {
  async fetch(): Promise<Response> {
    const instance = await WebAssembly.instantiate(mod);
    return Response.json({ sum: instance.exports.add(2, 3) });
  },
};
```

| Imported file | What the code receives |
| --- | --- |
| `.wasm` | a `WebAssembly.Module` |
| `.bin` | an `ArrayBuffer` |
| `.txt`, `.html`, `.sql` | the text of the file |

> **The same code on Cloudflare**
> A function that doesn’t import `@poadio/functions` runs as is in a Cloudflare Worker, and vice versa. Only `env.POAD_*` and the `@poadio/functions` module are specific to poad.

> **On poad.io**
> Commit `poad/functions/package.json` and `package-lock.json`; `node_modules` never goes into git. On deploy, poad.io installs the packages itself from the commit’s `package-lock.json`, and only the files your functions import are sent. Locally, nothing changes: functions read the `node_modules` on your machine.

### Dependencies on deploy

- Exact install of the lockfile (`npm ci`), without install scripts; development dependencies are excluded.
- An unchanged lockfile installs nothing again: the install is cached by its fingerprint.
- Only packages from the public npm registry (`registry.npmjs.org`, with their integrity hash): no git, file or link dependency.
- The deployed content, packages included, fits in 900 KB compressed.

If the install fails, the deploy is refused and the environment keeps its commit:

| Code | What to do |
| --- | --- |
| `functions_lockfile_missing` | `package.json` has `dependencies` but no lockfile: `cd poad/functions && npm install`, then commit `package-lock.json`. |
| `functions_lockfile_invalid` | A package comes from somewhere other than the public registry, a link, or a lockfile that is too old (version 1): reinstall with a recent npm. |
| `functions_deps_failed` | `npm ci` failed: lockfile out of sync with `package.json`, package not found or timeout. Run `npm install` again and commit the lockfile. |
| `functions_deps_missing` | Warning: a function imports a package missing from the lockfile. The deploy goes through, the function will be in error. |

Logs: `poad logs deploy`, line “functions dependencies installed” (packages, files, cache used or not).

## Memory of a function

Each function runs in its own process, with its own memory: about one eighth of the project’s memory, 2 GB at most. A function that goes over it is stopped alone; the others keep running, and it restarts by itself.

- The current call gets `503` with the code `function_memory_limit`, the function name and its limit.
- The logs have a `function_memory_limit` line with the function and the request id: `poad logs functions`.
- Read a large response in pieces (`response.body`) or page by page, not in one go with `response.json()`.

A folder that only has `function.json` yet is “no code”, not in error: it answers `503 function_pending` until `index.ts` arrives.

## Variables and logs

- The project’s variables arrive in `env`: `env.API_URL`.
- `console.log` writes to the project’s logs, with the function’s name.
- A function that fails to build is flagged in the Functions screen, with the error.

## In the console

- Automation › Functions
- Delivery › Logs
