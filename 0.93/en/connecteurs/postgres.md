# PostgreSQL

> Runs a SQL query on a PostgreSQL database and returns the rows as JSON.

*The flow hands the parameters and the credential to the container; the step returns its result to the following ones.*

- Flow step — postgres@1.0.0
- Credential — PostgreSQL
- Container — postgres:17.2-alpine
- Result — rows, row_count, truncated

## In a flow

In the flow editor, the “PostgreSQL” step is in the “Databases” group: drag it onto the graph, then configure it in its panel. In the flow file, it is a step of type `connector`, which names the connector and its version: `postgres@1.0.0`.

```json
{
  "id": "postgres",
  "name": "postgres",
  "type": "connector",
  "connector": "postgres@1.0.0",
  "credential": "mon-postgres",
  "params": {
    "sql": "SELECT id, nom FROM clients WHERE actif",
    "mode": "rows",
    "max_rows": 1000
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name. `credential` is the name of a credential in your project.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `sql` | SQL | yes | — | SQL query. In “Read rows” mode: a single statement that returns rows (SELECT, or INSERT / UPDATE / DELETE with RETURNING). |
| `mode` | choice: `rows` (Read rows), `execute` (Run a script) | no | `"rows"` | Mode. “Run a script” runs the SQL as is in a transaction (several statements, DDL...) and returns no rows. |
| `max_rows` | number, from 1 to 100000 | no | `1000` | Maximum number of rows. Beyond that, the rows are cut off and “truncated” is true. Only used if `mode` is `rows`. |

Parameters go in `params`. A value can contain an expression, replaced at run time: `{{ input.dossier }}`, `{{ vars.API_URL }}`. A missing optional parameter takes its default value, if it has one.

## Without a credential: the project database

Without a credential or a connection, the step queries this project’s database. It is the default choice in the editor (“Project database”); in the file, just leave out `credential`. The query is run by the flows service, without a container: the step can therefore run inside a “For each” loop, and on a hosted engine.

```json
{
  "id": "tickets",
  "name": "tickets",
  "type": "connector",
  "connector": "postgres@1.0.1",
  "params": { "sql": "select id, sujet from tickets where relance_due" }
}
```

The role used is a temporary role, created for the step and removed afterwards, which inherits the rights of `service_role`: the same as a function called with the service key.

| What it can do | What it cannot do |
| --- | --- |
| Read and write the API tables, without RLS (like the service key). | Change the structure of tables (not the owner: no ALTER, no DROP). |
| Call the functions open to `service_role`. | Read poad’s internal tables (`_poad`), become a superuser, or take another role (`SET ROLE`). |

> **Why this role**
> A flow is project code running on the server: it needs to read and write every row, like a function with the service key. The superuser or the owner of the tables would also grant the right to change the database structure and to read poad’s internal data: useless for a step, so refused. For an external database, or narrower rights, give a `postgres` credential.

The step’s logs carry `database: project`, `db_role: service_role`, the number of rows and the duration; never the query, nor the name of the temporary role, nor its password.

## Credential

This step needs a credential of type `postgres` (PostgreSQL). Create it in the External services screen (a connection of this type), then give its name to the step: `"credential": "mon-postgres"`.

Connection to a PostgreSQL database.

| Field | Type | Required | Role |
| --- | --- | --- | --- |
| `host` | text | yes | Host. |
| `port` | number | yes | Port. |
| `database` | text | yes | Database. |
| `user` | text | yes | User. |
| `password` | secret | yes | Password. |
| `sslmode` | text | no | SSL mode. disable, allow, prefer, require, verify-ca or verify-full. |

> **The secret does not leave the engine**
> The flow file contains only the name of the credential. Its values are handed to the container at run time; they appear neither in an expression nor in the logs.

## What the step returns

| Key | Type | Description |
| --- | --- | --- |
| `rows` | list | Rows returned by the query, one object per row (column → value). |
| `row_count` | number | Number of rows returned. |
| `truncated` | boolean | True if the query had more rows than the requested maximum. |

A step placed after it reads a key by the step’s name: `{{ steps.postgres.rows }}`.

## Run

| Setting | Value |
| --- | --- |
| Reference | `postgres@1.0.0` |
| Image | `postgres:17.2-alpine` |
| Resources | 0.5 core, 512Mi of memory |
| Maximum duration | 600 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | sql, postgresql, database, query |

The step runs alone, in a fresh container. What the container writes to its output reaches the project logs, with the name of the flow, of the run and of the step.

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
