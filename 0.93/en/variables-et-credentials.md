# Variables and connections

> Two places for what changes from one environment to another. Variables hold what can be read. Connections hold external services and their secrets.

*Same code everywhere: only the value changes, and a secret never leaves the engine.*

- Variable — API_URL, PUBLIC_TITLE
- Read everywhere — functions, flows, SQL, application
- Connection — type, values in the vault
- Engine egress — secret to the type’s hosts

## Variables

A variable has a default value, specific to the project, and can have a value specific to this engine. The same project thus runs locally and in production without changing a line.

| From | How to read it |
| --- | --- |
| A project function | `env.API_URL` |
| A flow step | `{{ vars.API_URL }}` |
| SQL (function, policy) | `poad.env('API_URL', 'valeur de repli')` |
| The application | `poad.env.get('PUBLIC_TITLE')`, for `PUBLIC_` variables only |

> **A variable is not a secret**
> Its value can end up in a flow run or in a log. A password, a token or an API key goes into a connection.

## Public variables

A variable whose name starts with `PUBLIC_` is served to applications. The application then has only two fixed values, the project address and its `anon` key: everything else comes from the backend, and a value changed in the console reaches the open applications.

```typescript
await poad.env.load();                         // at startup
poad.env.get('PUBLIC_TITLE');
const stop = poad.env.subscribe((env) => { /* a value changed */ });
```

`poad gen env` writes the types of the public variables, so that the editor completes their names.

## Connections

A connection gathers what is needed to reach an external service: an API (Airtable, Notion, OpenAI…), a database, an email or file server. It has a type, which describes its fields, its secrets, its address, the “Test” call and the only hosts that receive its secret. The Connections screen shows them as tiles, with their usage (“used by 3 sources, 2 functions, 1 flow”); “New connection” opens the grid of types, with a search and a filter by family (Applications, AI, Databases, Infra, Generic).

- The values are in the database vault, one per environment: production and a cloned environment each have their own. A secret is encrypted and never shown again; when editing, a secret field left empty keeps its value.
- “Test” tries the values even before saving: meta makes a call through the egress, and returns a status and a duration, never the response body or a secret.
- Allowed hosts: the secret is only sent to the hosts declared by the type (`api.airtable.com` for Airtable), even after a redirect. An address outside these hosts is refused (`egress_secret_host_refused`); generic types allow the host of the chosen address.
- Advanced options: egress rules (rate `5/s`, timeout `30s`, allowed paths and methods, retry on 429 and 5xx). The type’s defaults apply as long as nothing is entered.
- Code calls it by its name: `await env.MON_AIRTABLE.fetch('/v0/…')` in a function, `connection: mon-airtable` in a flow step. The `credential:` key in flows is still accepted.
- A connection in use can only be deleted after a warning that lists its usage; one used by a setting (AI, Emails, Storage) must first be replaced on that setting’s screen.

## Connection types and catalog

Types come from three places, in this order: the project’s own (`poad/connections/types/<id>.yaml`, with an optional `<id>.svg` icon), the public catalog `poadio/connections-catalog`, embedded in the engine at a pinned version (offline, reproducible), and the old credential types, kept for migrated connections but no longer offered for creation.

A project type with the same identifier as a catalog type replaces it. A type can extend another (`extends: generique-bearer`): this is how the catalog derives its major connectors from the generic ones.

> **Credentials turned into connections**
> On update, each existing credential becomes a connection of its old type, without changing its values or its usages. Old links to the Credentials screen lead to Connections.

## API sources

A connection whose type can read as a table (Airtable, Notion, NocoDB, Calendly, Google Sheets…) becomes a source: Sources screen, “New source”, origin “Connector”. Choose the connection (or create one), the object level by level (a base, then a table…), optional parameters described by the type (a view, a filter formula), read a preview, keep the columns you want.

| Mode | What it does |
| --- | --- |
| Direct | Foreign table: nothing is copied, outside the quota. Each query reads the API through the engine egress; simple filters that the type can translate are passed on to the API. |
| Synchronized | Copy refreshed periodically by a flow (every hour by default); it counts toward the project quota and requires a key. |

A Postgres connection leads to the linked table wizard, prefilled. The MySQL linked table arrives with poad 0.70.

## Who can change them

Only project administration changes them: the console, the CLI, or a call with the `service_role` key. Project code only reads them. Changing a variable takes effect immediately on the functions and flows that read it.

## What git keeps

What the console sets here is written into the project, without any secret value, and follows git: a changed file (git checkout, `poad pull`, deploy) is applied within seconds.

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

`values`: the non-secret fields (host, port, sender, region, endpoint, bucket…). `secrets`: only the names of the secrets, to enter in each environment. `uses`: where each connection serves; `"storage.backend": null` means the engine disk. A connection the file expects and the environment lacks takes its values back when it is created: only the secrets are left to type.

> **What is never applied on its own**
> A new address (host, port, endpoint…) for a connection that has secrets: enter them again in the console, otherwise they would go to an address nobody checked. Another storage place: it goes through Storage › Settings, which says what will be deleted.

The default AI provider and models chosen in the AI screen are kept the same way in `poad/ai/settings.json`. They come before `[ai]` of `poad/config.toml`, which still applies when the file sets nothing.

```json
{
  "default_provider": "anthropic",
  "models": {
    "anthropic": "claude-sonnet-5-5"
  }
}
```

## In the console

- Project › Variables
- Project › Connections
