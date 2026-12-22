# External databases

> PostgreSQL, MySQL, Oracle, SQL Server or a SQLite file from the Storage: one connection, linked tables read without copying, and writes only if you allow them.

A database that lives elsewhere (the ERP, accounting, a data warehouse) plugs into your project through a connection. You read it in SQL like a table of the project, without copying anything: it is a **linked table**. Your functions, your flows and the MCP can query it too. Everything is **read-only by default**.

| Database | Connection type | Good to know |
| --- | --- | --- |
| PostgreSQL | PostgreSQL database (Base PostgreSQL) | Port 5432 by default. |
| MySQL, MariaDB | MySQL database (Base MySQL) | Port 3306 by default. |
| Oracle | Oracle database (Base Oracle, or Oracle Database) | Port 1521; the “Service” field takes the SERVICE_NAME, for example `ORCLPDB1`. |
| SQL Server, Azure SQL | SQL Server database (Base SQL Server, or Microsoft SQL Server) | Port 1433; a SQL Server login, not a Windows account. |
| SQLite | SQLite file (Fichier SQLite) | A file in the project Storage (`.sqlite`, `.sqlite3`, `.db`), 512 MiB at most. No network. |

## Declare a connection

In **Project › External services**, create a connection of your database’s type. Fill in host, port, database (service for Oracle), user, password and encryption (TLS). For a SQLite file, only pick the file in the Storage.

The file `poad/connections/<name>.yaml` holds the type and follows git. The values go to the vault, one per environment: the password is never written to a file or a log. See [Variables and connections](https://docs.poad.io/0.93/en/variables-et-credentials/).

```yaml
# poad/connections/entrepot.yaml
type: generique-oracle      # or generique-postgres, -mysql, -sqlserver, -sqlite
# host, port, service, user, password and TLS: in the vault, one value per environment
```

“Test” tries the connection and returns the result, or the database’s error. From the command line:

```shell
# the password never goes on the command line: POAD_SECRET_<KEY> variable
POAD_SECRET_PASSWORD=… poad connection add entrepot --type generique-oracle \
  --set host=oracle.exemple.fr --set port=1521 --set database=ORCLPDB1 --set user=lecteur

poad connection test entrepot
```

### Encryption (TLS)

| Choice | What happens |
| --- | --- |
| Required (default) | The connection is encrypted, but the certificate is not checked. For a database with an internal or self-signed certificate. |
| Required, certificate and host name verified | Encrypted, and the certificate is checked against the host name. Advised for Azure SQL. |
| Disabled | Plain text: avoid it outside a trusted network. On SQL Server, only the login stays encrypted. |

A MySQL linked table goes through a relay: “Required” encrypts and checks that the certificate comes from a known authority, but not its name. A MySQL server with a self-signed certificate is read with “Disabled”.

## Linked tables

In **Data › Sources**, “New source”, origin “Connector”, pick the connection. For Oracle, SQL Server and SQLite, the connection holds everything: click “Test”. For PostgreSQL and MySQL, the wizard opens prefilled (host, database, TLS), then “Test the connection”.

You then pick the schema (except for MySQL) and the table, among those the connection’s user can read. Columns are proposed from the remote table: keep, rename or retype them. The local table is created in `public`.

When the database has several tables, the “Several tables” card lists them with a checkbox each: “Filter”, “Select all”, then “Create N linked table(s)”. Each checked table becomes a linked table, with **one migration per table**. The migration holds no username and no password.

- **“Who can read?”** is chosen at creation: **All** (visitors and signed-in users), **Signed in** (without an account: 403) or **Nobody** (left out of the API, 403 `not_exposed`: read it in SQL). You change it later in the table’s API card.
- **Read-only through the API**: a linked table is served like a view. A write gets 405, even when the connection allows writes.
- **The primary key is read** and checked by default. It is indicative: nothing is stored by key, it documents the table and helps joins.
- **Nothing is copied**: every request reads the remote database. If it is slow or down, so is the request. Only a SQLite file is copied (see below).
- Simple filters (equality on an integer, `is null`…) are passed to the database; the rest is filtered by Postgres after reading.

```sql
-- A linked table reads like a table of the project
select v.id, v.vu, c.nom
from public.ventes v                  -- SQL Server, read on every request
join public.communes c on c.id = v.commune_id
where v.id > 1000;                    -- filter on an integer: passed to SQL Server
```

### Types and geometries

| Database | Geometries | Other types |
| --- | --- | --- |
| Oracle | `SDO_GEOMETRY` read as PostGIS `geometry`, with the SRID of the spatial metadata (8307, 8192 and 4327 become 4326). | `DATE` → `timestamp(0)`; `NUMBER` without precision → exact `numeric`, never a float; `JSON` → `jsonb`. |
| SQL Server, Azure SQL | `geometry` and `geography` read as PostGIS `geometry`, with each value’s SRID: the column imposes no SRID. | `uniqueidentifier` → `uuid`; `datetime` → `timestamp(3)`; `datetimeoffset` → `timestamptz`; `money` → `numeric(19,4)`. |
| MySQL, MariaDB | Proposed as `text`. | `ENUM`, `bit` and `set` as `text`. |
| SQLite | — | The declared type, following SQLite’s affinity rules. 200 rows are read: values of another kind than the type (text in an `INTEGER`, a non-ISO date) make it propose `text`. |

## Write to the database

A database connection is read-only everywhere: functions, flows, MCP, console, linked tables. To write, check “Allow writes” on the connection. The console warns: “poad will be able to change this database: functions, flows and MCP. Prefer a limited account.”

```yaml
# poad/connections/entrepot.yaml
type: generique-postgres
allow:
  write: true      # poad may write: functions, flows, MCP
```

- **A single statement** is allowed: `INSERT`, `UPDATE`, `DELETE` or `MERGE`, also inside a `WITH`. Everything else (creating a table, `EXEC`, several statements…) stays refused.
- Without the checkbox, the write is refused before reaching the database: 403 `dbgate_write_refused`, with the connection name and the file to change.
- The write runs in a transaction, committed only if the response is not cut (otherwise rolled back, 413).
- A SQLite file stays read-only, even with the checkbox. So does a linked table.
- Give poad an account limited to the tables it needs. For read-only on SQL Server, a member of `db_datareader` is enough.

| From | Call | In the logs |
| --- | --- | --- |
| A function | `db('entrepot').query(sql, params, { mode })` from `@poadio/functions` | `function`, `request_id` |
| A flow | “Database” step (`database@1.0.0`), no container | `flow`, `run_id`, `step` |
| The MCP | `connection_query` tool (`connections:run` right; writing also needs the Development profile) | `caller: meta` |

Parameters are bound in the order of the engine’s markers: `$1` (PostgreSQL), `?` (MySQL, SQLite), `:1` (Oracle), `@p1` (SQL Server). `mode: 'rows'` returns the rows; `mode: 'execute'` returns the number of rows affected.

```typescript
import { db } from '@poadio/functions';

export default {
  async fetch(request: Request): Promise<Response> {
    // Read: bound parameters, never a value pasted into the SQL
    const { rows } = await db('entrepot').query('select id, nom from clients where pays = $1', ['FR']);

    // Write: only if the connection has allow.write
    const r = await db('entrepot').query('insert into visites(page) values ($1)', ['/'], { mode: 'execute' });
    return Response.json({ clients: rows, ajoutees: r.rowsAffected });
  },
};
```

```json
{ "type": "connector", "connector": "database@1.0.0", "connection": "entrepot",
  "params": { "sql": "insert into visites(page, vue_le) values ($1, now())", "params": ["{{ trigger.page }}"], "mode": "execute" } }
```

Without “Allow writes”, the step fails without a retry. See [Flows](https://docs.poad.io/0.93/en/flows/) and [Functions](https://docs.poad.io/0.93/en/fonctions/).

## The egress and its rules

Functions, flows, MCP, “Test”, inspection and Oracle and SQL Server linked tables reach the database through the engine’s egress, like every outbound call. A MySQL linked table goes through a relay of the egress. A SQLite file is read from the Storage, with no network.

- Internal addresses are always refused (private network, localhost, link-local, the engine itself): `egress_internal_address`.
- The name is resolved once and the connection goes to the verified address; TLS is negotiated on the host name.
- In the egress’s “declared only” mode (`[egress]` in `poad/config.toml`), a host that is neither in the project’s list nor a connection’s address is refused: `egress_not_declared`.

## Logs

Every call leaves a line in the log sink, service `dbgate`: connection name, engine, number of rows, write or not, duration. Never the SQL, the bound values, the username or the password. See [Logs](https://docs.poad.io/0.93/en/journaux/).

```shell
poad logs dbgate                          # one line per call: test, inspection, query, read
poad logs dbgate connection=entrepot
poad logs dbgate event=db_refused         # refused before the database (write not allowed…)
poad logs dbgate event=db_scan            # reads of Oracle, SQL Server, SQLite linked tables
poad logs egress caller=dbgate            # every tunnel opened by the egress
```

## Known limits

- **SQL Server, dates and times**: a filter on a `datetime`, `datetime2` or `datetimeoffset` column is never passed on, because SQL Server does not round like Postgres. Postgres filters after reading. Only filters on `date` are passed on.
- **SQL Server, `<>` on text**: never passed on, because the collation often ignores case and trailing spaces. `=` and `in` are; Postgres re-checks the rows returned.
- **SQL Server, `geography`**: read as PostGIS `geometry`, with no `geography` type. For a calculation on the sphere, convert on the Postgres side (`::geography`).
- **Oracle, filters**: never on a `numeric`, a geometry, binary data, `jsonb`, nor an `in` of more than 1,000 values. Never on the empty string, which Oracle treats as NULL.
- **Oracle and SQL Server, `LIMIT` from psql**: when a client stops in the middle of a page and disconnects right away, the session opened on the remote database stays up to 60 s. Through the API, it closes within a second.
- **SQLite**: the file is copied (512 MiB at most, otherwise `dbgate_byte_cap`), never changed. Replacing the file in the Storage updates the table; a read already started finishes on the old copy. No filter passed on for `<>` between texts, dates, booleans or decimals.
- **MySQL**: no column renaming in a linked table; the certificate’s name is not checked (see TLS).
- **PostgreSQL, linked table**: it is read by Postgres itself and still goes out directly, not through the egress. The address is still checked at save time, on every reload and on every test.
- **Caps**: 100,000 rows, 64 MiB and 16 MiB per cell for a read; beyond, an error (`dbgate_row_cap`, `dbgate_byte_cap`), never a response silently cut. Timeout of 30 s by default, 120 s at most (`dbgate_timeout`). At most 32 connections at a time (`dbgate_busy`).

## In the console

- Project › External services
- Data › Sources
