# Published API

> A published API opens part of your project to third parties: partners, customers, other systems. You choose the routes, you hand a key to each consumer, and the documentation publishes itself.

*The consumer only knows the API’s address and its key. Each route serves something the project already has.*

- Consumer — partner, other system
- Key — scopes, rate, quota
- Route — /api/v1/regions
- Source — table, view, query, function, flow
- Response — JSON, documented

## What it’s for

`/rest/v1` is the API of your own application: it exposes the tables, and the RLS rules and the user’s session decide what they see. It isn’t meant to be given to a third party.

The published API, at `/api/<version>/…`, is made for them. It only shows the routes you declare, with the columns and filters you choose. Each consumer has its own key, rights and limits, and you see what it calls.

| Question | Data API (/rest/v1) | Published API (/api/<version>) |
| --- | --- | --- |
| For whom | Your application | Third parties |
| Who calls | A signed-in user, or the anon key | A consumer, with its key |
| What is visible | The tables, according to the RLS rules | The declared routes, nothing else |
| What changes over time | Follows the database | A published version never moves again: the next one is called `v2` |

> **The definition is the only barrier**
> A route reads with the service_role key, which bypasses the RLS rules. What it returns is therefore exactly what the definition declares: the table, its columns (`fields`), its filters, its fixed filter (`where`). Publish selected columns rather than the whole table.

## The definition file

Each version is a `poad/api/<version>.json` file, stored in git with the project. `poad/api/v1.json` is served at `/api/v1/…`. The Routes screen (API section of the menu) writes it for you; you can also edit it by hand, and the engine rereads it.

```json
{
  "title": "Regions reference",
  "routes": [
    {
      "method": "GET",
      "path": "/regions",
      "summary": "List of regions",
      "tag": "Regions",
      "source": { "type": "table", "name": "regions" },
      "fields": ["code", "nom", "population"],
      "filters": ["code", "nom"],
      "order": ["nom"],
      "limit": 50
    },
    {
      "method": "GET",
      "path": "/regions/{code}",
      "summary": "One region",
      "tag": "Regions",
      "source": { "type": "table", "name": "regions", "by": "code" },
      "fields": ["code", "nom", "population"]
    },
    {
      "method": "POST",
      "path": "/commandes",
      "summary": "Create an order",
      "tag": "Orders",
      "source": { "type": "function", "name": "creer-commande" },
      "scopes": ["commandes"],
      "params": [{ "name": "produit", "in": "body", "type": "string", "required": true }]
    }
  ]
}
```

A definition with a problem is never saved by the console: the service checks it first, and each problem is shown under the field concerned. A file edited by hand that has a problem is no longer served as long as the problem remains: the Routes screen flags it at the top of the version.

| Route key | What it sets |
| --- | --- |
| `method`, `path` | The call. A path parameter is written `{nom}`. |
| `summary`, `description`, `tag` | What the documentation shows; `tag` groups routes together. |
| `source` | What the route serves: see “The five sources”. |
| `fields`, `filters`, `where`, `order`, `limit`, `maxLimit` | For a table or a view: returned columns, offered filters, fixed filter, sort order, page size. |
| `params` | For a query, a function or a flow: the expected parameters, checked before the call. |
| `public`, `scopes` | Who can call: everyone, or the consumers that have one of the scopes. |

## The five sources

| Source | Methods | What the route does |
| --- | --- | --- |
| `table` | GET | Reads a table: a paginated list (`?limit=`, `?offset=`), or a single row with `"by"`. |
| `view` | GET | Reads a view, the same way. |
| `query` | GET, POST | Runs a named query from `poad/queries`, with the declared parameters. |
| `function` | all | Calls a function of the project: every write goes through it. |
| `flow` | POST | Starts a flow and immediately returns the run’s identifier; its state is then read at `/_runs/<identifiant>`. |

On a list, the consumer filters on the columns in `filters`: `?nom=Bretagne`, or `?population.gte=1000000`. The fixed filter `where` always applies, and it can depend on the consumer: each one then only sees its own rows.

```json
"source": { "type": "table", "name": "commandes" },
"where": { "client": "{{ consumer.name }}", "region": "{{ consumer.meta.region }}" }
```

`{{ consumer.name }}` is the consumer’s name, `{{ consumer.meta.region }}` a piece of information stored on its record. If the consumer doesn’t have this information, the call is refused: it never turns into an unfiltered read.

> **In a function, check where the call comes from**
> A function called by the published API receives the consumer’s name in the `x-poad-consumer` header. Anyone can set this header by calling the function directly: only trust the `x-poad-consumer` header if `caller(request)?.role === 'service_role'`.

```typescript
import { caller } from '@poadio/functions';

const parApi = caller(request)?.role === 'service_role';
const consommateur = parApi ? request.headers.get('x-poad-consumer') : null;
if (!consommateur) return Response.json({ error: 'reserved for the published API' }, { status: 403 });
```

## Consumers, keys and limits

A consumer is a third party you open the API to. In **API › Consumers**, you give it a name, scopes, a rate per minute and, if you want, a daily quota and the list of addresses from which its keys are accepted. Consumers and their keys live in the database, not in git.

**1. Create the consumer**  
Its name can’t be changed afterwards. Its scopes open the routes that require one; a route without a scope accepts any valid key.

**2. Create a key**  
It is shown only once: copy it right away. The project only keeps its fingerprint; nobody can read it again.

**3. Hand it over**  
Through a secure channel. The consumer sends it in the `Authorization` header, never in the address.

```bash
curl -H 'Authorization: Bearer <key>' https://<project address>/api/v1/regions
```

| Limit | What happens when it’s reached |
| --- | --- |
| Rate per minute | 429 response; the `Retry-After` header says in how many seconds to retry. |
| Daily quota | 429 response until midnight UTC. |
| Missing scope | 403 response: the key is valid but doesn’t open this route. |
| Consumer disabled, key revoked | 403 or 401 response. A revoked key can’t be restored: create another one. |
| Address not allowed | 403 response (`ip_not_allowed`): the call comes from an address outside the project’s or the consumer’s lists. |

> **One key per use**
> A consumer can have several keys: one for production, one for its tests. To switch without downtime, create the new one, give them time to put it in place, then revoke the old one.

Consumers and their rights (scopes, rate, quota, addresses, `meta`, enabled or not) are kept in `poad/api/consumers.json`, versioned in git with the definitions. Each change made in the console rewrites this file; a changed file (git checkout, `poad pull`, deploy) is applied to the project within seconds.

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

> **Never a key in the file**
> Keys belong to each environment: create them in the console of each one. A consumer removed from the file is disabled, not deleted: its keys come back with it.

The Usage screen counts calls and errors per consumer and per route. Each call also writes a line to the logs, under the `api` service, with the `consumer` and `route` attributes: the Logs screen filters on them.

## API access

**API › Access** configures the published API for the whole project. It writes `poad/api/settings.json`, stored in git next to the definitions; everything in it is optional, and the engine applies it within a few seconds, without a restart. These settings apply to the routes and the documentation, never to the console.

| Setting | What it does |
| --- | --- |
| API enabled | When disabled, all routes and the documentation respond 503 (`api_disabled`), without revoking anything. |
| Public documentation | When disabled, `/docs` and `/openapi.json` require a consumer’s key. |
| Rate | The default rate for a new consumer, the rate for public routes and the documentation (per address), and the number of refused calls tolerated per address. |
| Allowed addresses | Addresses or CIDR ranges. As soon as one address is allowed, any other is refused (403 `ip_not_allowed`); an address on the “never from” list is refused in every case. |
| Browsers (CORS) | The origins of web pages that can call the API from a browser. Empty: none. |
| Maximum body size | Beyond it, the call receives 413. |

```json
{
  "default_rate_per_minute": 120,
  "ip_allow": ["192.0.2.0/24", "2001:db8::/32"],
  "cors_origins": ["https://app.example.com"]
}
```

> **An invalid file closes the API**
> If `settings.json`, edited by hand, has a problem, the API responds 503 as long as the problem remains: a badly written address list must not open the API to everyone. The Settings screen shows the problem and fixes it.

> **CORS: only for a browser**
> A server-to-server call doesn’t need CORS. Only add an origin if a partner’s web page calls the API from its visitors’ browsers; the key it uses is then visible to everyone: give it few rights.

A call whose token comes from another branch gets `401 { error: { code: "token_other_branch" } }` (see [Sessions and branches](https://docs.poad.io/0.93/en/authentification/)).

## The public documentation

Each version publishes its documentation, without a key: it only shows what the definition declares. It’s the address to give a consumer along with its key. The Settings screen can restrict it to key holders.

| Address | What you find there |
| --- | --- |
| `/api/v1/docs` | The documentation to read in a browser, where each route can be tried with a key. |
| `/api/v1/openapi.json` | The OpenAPI 3.1 description, to generate a client or import it into a tool. |

The summaries, descriptions and tags of the routes make the quality of this documentation (`/api/v1/docs`): write them for someone who doesn’t know your project.

> **Change without breaking**
> Once a version has been handed to consumers, don’t remove a route from it and don’t change its shape. Create the next version in the Routes screen (it can take over the routes of the previous one), and let the old one keep serving while they migrate.

## In the console

- API › Routes
- API › Consumers
- API › Usage
- API › Access
- Automation › Functions
- Delivery › Logs
