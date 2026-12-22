# Variables and connections

> Two places for what changes from one environment to another. Variables hold settings, and secret keys in the vault. Connections hold the catalog’s services and their secrets.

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

> **A Text variable is not a secret**
> Its value can end up in a flow run or in a log. A password, a token or an API key goes into a connection if the service has a connector in the catalog, otherwise into a Secret variable (below).

## Secret variables

**One place for secrets.** A service that has a connector (SMTP, S3 storage, AI providers, OVH, Todoist…) goes through a connection (**Project › External services**). Any other secret is a variable of type **Secret** in **Project › Variables** (**Text** or **Secret** when creating it), referenced as `{{ vars.NAME }}`. Never a secret in a `PUBLIC_` variable, readable by any visitor. The banner of **Project › Variables** says so: “A service in the catalog: a Connection (Project › External services). Otherwise: a Secret variable here.”

- The hooks secret and the CAPTCHA key (**Users › Security**).
- The secrets of sign-in providers (**Users › Providers**).
- The tokens of flows.
- The headers of [external APIs](https://docs.poad.io/0.93/en/api-externes/).

- Its value goes to the engine’s vault. It is never read back: not by the console, the API, the MCP, nor in the logs. The screen only says **Set** or **To fill in**; **Replace** types a new one.
- It never shows up in the flow history (`•••`), in `poad logs`, nor in a versioned file. The status of a flow run returned to an application also shows `•••` in place of a secret value.
- Writing a secret in clear is refused: the console offers **Store**, which creates the variable and puts the reference `{{ vars.NAME }}` in its place.
- On a version upgrade, poad moves the former authentication secrets into variables on its own: `AUTH_HOOK_SECRET`, `AUTH_CAPTCHA_SECRET`, `AUTH_<PROVIDER>_<KEY>`.
- A flow started right after a variable is created finds it.
- Never in git: the variables file only keeps its name, its description and the fact that it is secret. No default value, no value per application, never `PUBLIC_`.
- Functions (`env.NAME`) and flows (`{{ vars.NAME }}`) read it like the other variables, on the server; an external API names it in its security. The project’s SQL and the API roles do not read it: `poad.env('NAME')` returns the fallback value.
- The **Used by** column says who reads it (an external API…); a name referenced but not declared yet is offered at the top, **To create**. A plain variable can become secret: its value moves to the vault.
- `poad push` and `poad pull` with `--with-secrets` take it along, vault to vault (CLI 2.81.93). MCP: `variable_set` with `secret: true`; `variable_list` never returns a secret value.

> **What “never read back” means**
> No API route, no API role and no project code reads the vault: not the console’s SQL editor, not migrations, not triggers ([Who runs your code](https://docs.poad.io/0.93/en/base-de-donnees/qui-execute-ton-code/)). Only poad uses it, to run your functions, flows and connections.

```shell
poad logs variable=TVDB_KEY      # variable_saved, variable_deleted: the name, never the value
```

On the command line, the SMTP password is asked hidden by `poad setup`, or read from standard input with `--smtp-pass-stdin`; never as an argument (`smtp.pass=…` is refused). An AI key goes into a connection of the project with `poad ai login <provider>`.

```bash
poad setup mail=smtp smtp.host=smtp.example.com          # password asked, hidden
cat smtp-pass.txt | poad setup mail=smtp smtp.host=smtp.example.com --smtp-pass-stdin
poad ai login anthropic                                    # the key goes into a connection
```

## Secrets and branches

What a new branch takes from the vault depends on where it is born.

|  | Locally | On poad.io |
| --- | --- | --- |
| Secret variables and connections | Copied from the starting branch. | Empty: the names stay, each value is “to fill in for this branch”. |
| AI settings and MCP | Copied: the connected assistant keeps working. | MCP tokens revoked; OAuth provider secrets empty. |
| Authentication signing keys | New: sign in again, API keys do not change. | New. |
| Start otherwise | `--without-secrets` (`poad branch create`, `load`, `reset`), or `[branches] copy_secrets = false` in `poad/config.toml`. | “Copy the secrets”, for Maintainers only (`copy_secrets` in the MCP). |

**Why two rules.** Locally, it is the same person, on the same machine, with the same files: the branch shows your secrets to no one new, and emptying them would break your flows, AI and assistant while protecting nothing. On poad.io, an environment is open to several people with different [roles](https://docs.poad.io/0.93/en/equipe/) (a Developer has no business reading the production payment keys): nothing is copied by default, and only a Maintainer chooses to copy the secrets.

- The rule holds for a new branch as for a new environment, including one started from a copy of another environment: the copied vault is emptied before the first deploy, unless a Maintainer chose to copy.
- You see what happened: `poad branch load` and `poad start` say it, the environment card writes it (“Secrets copied from main (12)”, “Secrets to fill in”), the MCP tool `env_list` returns it.
- Each copy or reset of the vault has its line in `poad logs`, with the count only, never a value.

```bash
poad branch create recette                    # secrets, AI and MCP copied
poad branch create essai --without-secrets    # empty vault, values to fill in
poad logs event=branch_secrets_copied         # or branch_secrets_reset
```

## Public variables

A variable whose name starts with `PUBLIC_` is served to applications. The application then has only two fixed values, the project address and its `anon` key: everything else comes from the backend, and a value changed in the console reaches the open applications.

```typescript
await poad.env.load();                         // at startup
poad.env.get('PUBLIC_TITLE');
const stop = poad.env.subscribe((env) => { /* a value changed */ });
```

`poad gen env` writes the types of the public variables, so that the editor completes their names.

## Connections

A connection gathers what is needed to reach an external service: an API (Airtable, Notion, OpenAI…), a database, an email or file server. It has a type, which describes its fields, its secrets, its address, the “Test” call and the only hosts that receive its secret. The External services screen shows them as tiles, with their usage (“used by 3 sources, 2 functions, 1 flow”); “New connection” opens the grid of types, with a search and a filter by family (Applications, AI, Databases, Infra, Generic).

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
> On update, each existing credential becomes a connection of its old type, without changing its values or its usages. Old links to the Credentials screen lead to External services.

## API sources

A connection whose type can read as a table (Airtable, Notion, NocoDB, Calendly, Google Sheets…) becomes a source: Sources screen, “New source”, origin “Connector”. Choose the connection (or create one), the object level by level (a base, then a table…), optional parameters described by the type (a view, a filter formula), read a preview, keep the columns you want.

| Mode | What it does |
| --- | --- |
| Direct | Foreign table: nothing is copied, outside the quota. Each query reads the API through the engine egress; simple filters that the type can translate are passed on to the API. |
| Synchronized | Copy refreshed periodically by a flow (every hour by default); it counts toward the project quota and requires a key. |

A Postgres connection leads to the linked table wizard, prefilled. MySQL, Oracle, SQL Server and SQLite have linked tables too: see External databases.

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
> A new address (host, port, endpoint…) for a connection that has secrets: enter them again in the console, otherwise they would go to an address nobody checked. Another storage place: it goes through Storage › Location, which says what will be deleted.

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
- Project › External services
