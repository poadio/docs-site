# Database

> Your data lives in Postgres. The application reads and writes it directly, without you writing a server: the rules set on each table decide what each user sees.

*Every request carries the user’s token. The database applies your rules before answering.*

- poad.from('notes') — select, find, create…
- User’s token — who is asking
- RLS policies — what they are allowed to see
- Table — the allowed rows

## Read rows

```typescript
// Columns and linked tables in one string, filters as chained calls
const { data: orders, error } = await poad
  .from('orders')
  .select('id, title, customer(name, city(name)), lines(qty, product(name))')
  .where({ paid: false, created_at: { gte: '2026-11-01' } })
  .order('created_at', 'desc')
  .limit(20);
// customer: an object or null; lines: an array, each with its product

// find is the same read, as a single options object
await poad.from('orders').find({
  select: ['id', 'title'],
  where: { paid: false },
  include: { customer: { select: ['name'] }, lines: { count: true } },
  order: [['created_at', 'desc']],
  limit: 20,
});
```

| Method | What it returns |
| --- | --- |
| `select('id, title, customer(name)')` then `.where()` `.order()` `.limit()` `.offset()` `.include()` | Rows, like `find`: the request is sent on the first `await`, once. `.single()`: one row or `null`; `.count()`: a number. `select()` or `select('*')`: every column. |
| `find({ select, where, include, order, limit, offset })` | Rows, 1,000 at most by default. The same read as `select`, as one object. |
| `findOne(…)` | One row, or `null`. |
| `get(clé)` | One row by its primary key. |
| `count({ where })` | A number. |
| `aggregate({ group, count, sum, avg, min, max })` | One row per group. |

## Filter with where

A value means “equal to”. `null` means “empty”. An array means “one of these values”. An object gives operators, all of which must hold.

```typescript
where: {
  done: false,
  priority: ['high', 'urgent'],
  score: { gte: 2, lt: 10 },
  title: { ilike: '%poad%' },
  'meta.lang': 'fr',                              // in a JSON column
  or: [{ reviewer_id: null }, { done: true }],
  not: { archived: true },
}
```

Operators: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `like`, `ilike`, `is`, `not`, `between`, `contains`, `containedBy`, `overlap`, and `match` for full-text search.

A `relation.column` key reads a relation to a single row (a foreign key of the table): `'materiel.nom': { ilike: '%vélo%' }` keeps the rows whose linked equipment matches, under the linked table’s permissions (RLS). It also works inside an `or`, for `find`, `count` and `aggregate`; realtime and writes refuse it. A column of the table with the same name always wins (JSON column).

## Follow relations

Relations are inferred from foreign keys. If `notes.author_id` points to `profiles`, then a note has an `author`, and a profile has `notes`. In `select`, write them in parentheses, as many levels deep as needed: `select('id, author(name), comments(text, author(name))')` (a “one” relation gives an object or `null`, a “many” relation an array; `author(*)`: all its columns; `author!inner(name)`: only the notes that have one; `writer:author(name)`: returned under another name). `include`, chained or in `find`, adds a filter, order, limit or count:

```typescript
include: {
  author: { select: ['name'] },          // one row
  comments: { count: true },             // only their count
  tags: { where: { public: true }, limit: 5, required: true },
}
```

## Write

```typescript
await poad.from('notes').create({ body: 'Hello' }, { returning: ['id'] });
await poad.from('notes').update({ where: { id: 3 }, set: { done: true } });
await poad.from('notes').upsert({ id: 3, body: 'Fixed' });      // creates, or updates if it exists
await poad.from('notes').destroy({ where: { id: 3 } });
```

> **where is required to update and delete**
> `update` and `destroy` refuse to run without `where`: you don’t empty a table by accident. Without `returning`, a write returns `{ count }`.

## Coming from supabase-js?

`select('id, sujet, auteur(nom)')` is written as in supabase-js, and TypeScript checks the string: an unknown column or relation is underlined. Filters all go through a single call, `.where({ … })`, the same object used by application bindings, the MCP and the REST API. Other supabase-js methods (and Sequelize and Prisma’s `findAll`, `findMany`) are underlined in the editor and, at run time, throw an error that names the poad method, before anything is sent.

| supabase-js | poad |
| --- | --- |
| `.select('id, sujet')` | `.select('id, sujet')` (the same) |
| `.select('*, auteur(nom), commentaires(texte)')` | the same: `auteur` an object or `null`, `commentaires` an array |
| `.eq('statut', 'ouvert')`, `.in('id', [1, 2])`, `.is('fin', null)` | `.where({ statut: 'ouvert', id: [1, 2], fin: null })` |
| `.gt` `.gte` `.lt` `.lte` `.neq` `.ilike` | `.where({ age: { gte: 3 }, nom: { ilike: '%x%' } })` |
| `.or('a.eq.1,b.eq.2')` | `.where({ or: [{ a: 1 }, { b: 2 }] })` |
| `.order('date', { ascending: false })` | `.order('date', 'desc')` |
| `.limit(10)`, `.range(20, 29)` | `.limit(10)`, `.offset(20).limit(10)` |
| `.single()`, `.maybeSingle()` | `.single()` (one row or `null`) |
| `.select('*', { count: 'exact', head: true })` | `.select().where({ … }).count()` |
| `.insert(v).select()` | `.create(v, { returning: true })` |
| `.update(v).eq('id', 1)` | `.update({ where: { id: 1 }, set: v })` |
| `.delete().eq('id', 1)` | `.destroy({ where: { id: 1 } })` |

```typescript
// TypeError: poad.from('tickets').select(…).eq() does not exist:
//   use poad.from('tickets').select(…).where({ statut: 'ouvert' }). …
const { data } = await poad.from('tickets').select('id, sujet, auteur(nom)').where({ statut: 'ouvert' }).limit(1000);
```

## Decide who sees what

A table without rules is closed to applications. You open it with RLS policies: SQL conditions that Postgres itself adds to every request. In a policy, `auth.uid()` is the ID of the signed-in user.

```sql
alter table notes enable row level security;

create policy "everyone reads their own notes" on notes
  for select to authenticated
  using (auteur = auth.uid());
```

The RLS policies screen offers ready-to-use templates: readable by everyone, each user their own rows, restricted to a role.

> **A 42501 error is an RLS refusal**
> When `error.code` is `42501`, the request is correct but the user isn’t allowed. Look at the table’s policies, not your code.

> **An anonymous session also has the authenticated role**
> A visitor signed in with `signInAnonymously()` gets a token with the `authenticated` role, like a real account. A policy `to authenticated using (true)` therefore opens the table to them. Anonymous sign-in is off on every project created since engine 0.92.64; an older project may still have it, and the console then warns about it on Home. To restrict a table to real accounts, test `is_anonymous` in the token:

```sql
-- Read restricted to real accounts: anonymous sessions are excluded
create policy "real accounts only" on notes
  for select to authenticated
  using (not coalesce((auth.jwt() ->> 'is_anonymous')::boolean, false));

-- Writes: never from an anonymous session (restrictive: added to the other rules)
create policy "no anonymous writes" on notes
  as restrictive for insert to authenticated
  with check (not coalesce((auth.jwt() ->> 'is_anonymous')::boolean, false));
```

> **Policy helper functions belong in private**
> A helper function (often “with the owner’s rights”, so it doesn’t re-read a table under RLS) also works in `public`: the API doesn’t serve it, but the policy still calls it. In `private` (never exposed), it’s clearer: `private.est_admin()`.

## SQL functions

When a read or a write takes several steps, write it once in the database and call it by name. The SQL functions screen starts from templates and shows the SQL before applying it.

```typescript
const { data, error } = await poad.rpc('notes_chercher', { q: 'poad' });
```

- By default, a function runs with the caller’s rights: their RLS policies apply.
- You choose who can call it: `anon`, `authenticated`, `service_role`.
- `poad.env('NOM')` reads a project variable from SQL.

> **Whatever would bypass RLS stays private**
> A function “with the owner’s rights” (`security definer`), a view without `security_invoker = true` and a materialized view read everything, without RLS: the API never serves them to `anon` or `authenticated` (`poad.rpc()` and `/rest/v1` answer 403 `not_exposed`), nor in their documentation or their generated types. The `service_role` key, which already bypasses RLS, gets them: server code, functions, scripts (its documentation and `poad gen types role=service_role` mark them “reserved for service_role”). An app therefore can’t use them. They remain usable in SQL: by a policy, a trigger, another function. For an RPC that an app calls with elevated rights, expose an ordinary function that calls the “owner’s rights” function, and check the caller (`auth.uid()`). The console marks these objects “private”.

A function whose return type is “trigger” runs on its own when a table is written. The Triggers screen shows those of a schema, table by table, and attaches the same function to as many tables as you want: the modification date or auditing, for example. There you choose the timing (before or after), the events, the watched columns and a condition, such as `old.statut is distinct from new.statut`. A toggle disables a trigger without deleting it.

## Request timeout

Every API request stops after a timeout that depends on its token’s role. A request that is cut off answers `504`, code `57014`.

> **A query cut by RLS: the diagnosis**
> A policy that calls a function for every row (a bare `auth.uid()`, a `VOLATILE` function, a function given a column) can make a read time out. The `504` answer (`57014`) then names the policy at fault and the advice: wrap the call in `(select auth.uid())`, declare the function `STABLE`, index the compared column. The same diagnosis comes out in the SQL editor, the app inspector, the MCP server (`db_list_policies { performance: true }`) and the logs (`poad logs data event=statement_timeout_diagnosed`). When a policy is written (Policies screen, migration, SQL), poad warns, never refuses.

> **Index advice that really helps**
> An index is advised only when it would be used: never on a boolean column or a column where one value covers a large share of the rows (estimated from Postgres statistics, `selectivity`), except for a rare value, with a partial index (`where draft = true`). For an `OR` condition, one index per column of the `OR` (`or_group`), or nothing when a branch is a subquery or a column with low selectivity. Without statistics, run `analyze` on the table and ask again.
> **Functions called for every row**: the list of SQL functions (Functions screen, MCP `db_list_sql_functions`) flags in `per_row` a function called by a view, a policy or another function that Postgres cannot inline into the query (`plpgsql`, `SECURITY DEFINER`, `set search_path`, `VOLATILE`, reading tables): it runs separately for every row. Rewrite the call as a join or `exists (…)` on indexed columns, or make the function inlinable.

| Role | Timeout | Who uses it |
| --- | --- | --- |
| `anon` | 3 s | A visitor without a session. |
| `authenticated` | 8 s | A signed-in user. |
| `service_role` | 120 s, configurable | A function with `poadAdmin(env)`, a flow, a script: batch processing. |

```toml
[data]
service_role_statement_timeout = 300   # seconds; "500ms", "2min" also work; 0 = no limit
```

The setting is picked up at the next `poad start`. The timeouts for `anon` and `authenticated` stay short: a visitor’s slow request must not block the database.

> **The gateway follows the same timeout**
> A request through the project’s URL must start answering within 60 s. With the project’s `service_role` key (`poadAdmin(env)`, a flow step), the gateway waits for the timeout set above, 15 minutes at most. Beyond that, split the processing into batches, or run it in the database (`pg_cron`).

> **Data that never stops coming**
> Train timetables, vehicle or vessel positions: a [real-time stream](https://docs.poad.io/0.94/en/flux-temps-reel/) writes a GTFS-RT, WebSocket or SSE source into a table as it arrives, pushed in real time.

## Keep the structure in git

What you change in the console screens (a table, a policy, including on `storage.objects` or `realtime.messages`, a trigger, an enum, an extension, a role, a table’s API or realtime switch) is applied right away **and** written at once as a file in `poad/migrations/`; the message names it. A colleague who pulls the project gets the same database at startup.

Free SQL (SQL editor, `psql`, a tool, the MCP server’s `db_execute_sql`) waits in the Migrations screen, “To be saved” tab, until you save it as a file. Poad also puts there what Postgres does not report: roles created or changed in SQL, memberships (`grant x to y`), `alter role … set`, policies on `storage.objects`, `storage.buckets` and `realtime.messages`, triggers on `auth.users` (the classic `handle_new_user`) or `storage.objects`. Their origin reads “found by poad: made in SQL, outside the journal”. On the assistant side (MCP server), `db_execute_sql` says so in its result (`unsaved_structure`, code `structure_not_in_migration`) and `db_list_pending_changes { save: true }` writes it all as one migration. Roles poad creates itself never go there: temporary roles of flow steps (`flows_step_…`, also for tests and the runner), reserved roles (`poad_…`, `pg_…`, `supabase_…`…), roles marked `poad:` in their comment, roles with an expiry date (`valid until`). `db_execute_sql` only reports what **its own** SQL has just added: a try ended by `rollback` reports nothing.

> **Never a secret in a migration**
> A role with a password is never offered in “To be saved”: create it from the Roles screen, which writes its migration without the password, or by your own migration, then set the password on each database (Roles screen). A setting whose name looks secret (`alter role … set app.api_key = …`) is named (`-- SECRET : …`), never copied.

```bash
poad migration new ajout_notes   # an empty file to fill in
poad migrate                     # applies what is missing
poad db reset                    # starts from scratch: migrations, then poad/seed.sql
```

## The SQL editor and the poad_sql role

The SQL editor, the MCP server and the assistant work with the `poad_sql` role. This role owns your tables, views, functions and schemas, but it is not a superuser.

- You create tables, RLS policies and functions there.
- You read `auth.users`.
- You manage buckets.
- You try a query with `set role authenticated`.

The vault is never read back: secret variables and connection keys serve functions, flows and external APIs, and a read is refused (`secret_read_refused`).

These go in a migration (`poad/migrations/`):

- an extension of the list (PostGIS, pgvector, pg_cron…);
- a trigger on `auth.users`;
- a policy on `storage.objects`;
- a role;
- a `pg_cron` job;
- changing a `SECURITY DEFINER` function that already exists.

The migration is applied by `poad migrate` or on deploy. The details, and what changes in a trigger: [Who runs your code](https://docs.poad.io/0.94/en/base-de-donnees/qui-execute-ton-code/).

## Reference tables

Regions, departments, countries, statuses: some tables have content that is part of the application, just like their structure. In the Tables screen, the “Reference” toggle stores that content in the project, one file per table.

Here is `poad/reference/public.regions.jsonl`: one table row per file line, sorted by key, so that git shows exactly what changed.

```text
{"code":"11","nom":"Île-de-France"}
{"code":"84","nom":"Auvergne-Rhône-Alpes"}
```

| When | What happens |
| --- | --- |
| You edit a row in the console | The file is rewritten. It goes out with your next commit. |
| A colleague pulls the project | At startup, or on `poad migrate`, their database receives the file’s rows. |
| A row disappears from the file | It is deleted from the database, unless another table still uses it: the sync reports it and keeps it. |

> **The file is the source of truth**
> A reference table is read-only for the application. A row the application writes to it disappears at the next sync.

The table must have a stable primary key, such as an INSEE or ISO code, rather than a number assigned by the database. The structure, for its part, stays in the migrations: the sync runs after them.

## Linked tables

A linked table reads a table from another PostgreSQL database on every request, without copying anything: it is a foreign table (`postgres_fdw`). You create it in the Sources screen, “New source”, origin “Connector”, by choosing a PostgreSQL connection (host, database, user and password, stored in the vault): the linked table wizard opens prefilled, then “Test the connection”. The server connects read-only and offers the tables this user can read, then their columns, which you can keep, rename or retype.

```yaml
name: clients
mode: virtual
origin:
  kind: postgres
  host: db.example.com
  database: crm
  schema: ventes
  table: Clients
  credential: crm-lecture   # user and password: in the vault, never here
  sslmode: require          # require (default), verify-full or disable
table: public.clients
columns:
  id: { type: integer, from: id }
  nom: { type: text, from: Nom Client }
```

poad writes a migration (`source_clients_liee`) that creates the server and the foreign table. It contains no username or password: the verified address and the user mapping are set afterwards, from the vault, at startup, on every reload and on every test. Removing the source drops the foreign table, then the server if it is no longer used; the remote database is never touched.

| Rule | Why |
| --- | --- |
| Served like a view, read-only | Since 0.70, to whoever can read it (“Who can read?”: all, signed in, nobody), with an optional per-user filter: see “Remote and linked tables: like views”. A write gets 405. Readable by nobody, the API answers 403 `not_exposed`: then read it in SQL, through a `security_invoker` view or a function. |
| Internal addresses refused | Private network, localhost, link-local, names without a dot, the engine itself: refused at save time, on every reload and on every test. poad connects to the address it verified (`hostaddr`); the name stays the host’s, for TLS. |
| Nothing is copied | Every request queries the remote database: if it is slow or down, so is the request. For a copy kept up to date, choose a synced source instead. |

```sql
-- For the application: a view that reads with the caller's rights
create view public.clients_lecture with (security_invoker = true) as
  select id, nom from public.clients;
grant select on public.clients to authenticated;
grant select on public.clients_lecture to authenticated;
```

> **The password in the database**
> PostgreSQL keeps the user mapping’s password in its catalog: a full database backup (pg_dump) includes it. Give this remote user only the right to read the linked tables.

In the logs, every creation, test, refusal and removal carries the `source_name` attribute: `poad logs meta source=clients`. The “Test the connection” button in the Sources screen re-runs the address check and reads one row; `poad source test clients` does the same. MySQL, Oracle, SQL Server, a SQLite file from the Storage and allowed writes: see [External databases](https://docs.poad.io/0.94/en/base-de-donnees/bases-externes/).

## Remote tables (file)

A remote table turns a file into a project table, without importing it — anything `poad-files` reads: CSV, JSON, JSON-L, GeoJSON, TopoJSON, Parquet, XLSX or ODS workbook, XML, KML, KMZ, GPX, ICS calendar, zipped Shapefile, GeoPackage, FlatGeobuf. It is a foreign table (`file_fdw`: PostgreSQL starts `poad-files`, which streams the file). The file stays where it is, at a public http(s) URL or in the project’s Storage, and every request reads it again: once modified, it is seen as is at the next request. You create it in the Sources screen, “New source”, origin “Remote table (file)”: the URL, or the bucket and path, then “Test file access”. There is no format to choose: poad recognizes it from the extension, the declared type or the content (a zipped Shapefile by its `.shp`). The server reads a sample, sums up in one line what it detected (“CSV detected: separator ; · header · latin-1 · decimal ,”, “Shapefile detected: Lambert 93 (EPSG:2154) · layer communes”) and offers the columns, which you can keep, rename or retype. Manual settings (format, separator, encoding, sheet, layer…) are in “Advanced options”, collapsed by default; only a ZIP archive with several files asks for a choice up front: which one to read.

```yaml
name: arrets_bus
mode: virtual
origin:
  url: https://exemple.org/donnees/arrets.geojson
  # or, in the project’s Storage:
  # storage: { bucket: donnees, path: transport/arrets.geojson }
  format: geojson            # detected; written by the wizard (csv, xlsx, shapefile, gpkg, fgb, topojson…)
table: public.arrets_bus
key: [id]                    # optional, for information only
columns:
  id: { type: text, from: id }
  nom: { type: text, from: nom }
  code_commune: { type: text, from: insee }
  geom: { type: "geometry(Point, 4326)", from: geometry }
```

Nothing to choose for a CSV: the separator (`,` `;` tab `|` `:`), the header row, the encoding (utf-8, latin-1, windows-1252, utf-16), the decimal comma and dd/mm/yyyy dates are detected at “Test file access” and written to `csv` (`delimiter`, `header`, `encoding`, `decimal: ","`, `date: dmy`), where you can change them (the wizard’s “Advanced options”). Options of another format found while reading are written the same way in a block named after the format: `xlsx: { sheet: Mesures, header: 3 }`, `xml: { records: channel/item }`, `shapefile: { layer: communes }`, `gpkg: { layer: … }`, `topojson: { object: regions }`. A geometry in a projection other than WGS 84 (Shapefile in Lambert 93, GeoPackage…) keeps its SRID in the table, and poad creates alongside it a `<table>_4326` view that projects it to WGS 84 (`st_transform`, `security_invoker`). A compressed file (gzip, even twice) or a ZIP archive with a single file is read as is (`entry:` names the file in an archive that contains several). A JSON whose rows are further down says where in `root` (`data.items`). Each value is converted to the declared type; one that doesn’t fit becomes empty. A GeoJSON geometry becomes a PostGIS `geometry`.

Two engines read a remote table, shown in the Sources screen (“Engine”) and by `poad source ls`: `file_fdw` re-reads the whole file and lets Postgres filter; Wasm passes the requested columns and simple filters (`=`, `in`, `<`, `>`, `is null`…) to the reader and skips useless blocks thanks to the file’s layout. By default (`plan.moteur: auto`), Wasm is chosen for a file of at least 8 MB that has a key. Since engine 0.71.0 every type goes through Wasm, geometry and `numeric` included: the value is converted by Postgres as during an import (amounts exact to the cent, geometry with its SRID), and filters on those columns are applied by Postgres; filters on the other columns are still passed down.

You use it in SQL like a real table: filters, joins with the project’s tables, aggregates. The file is read in full on every request, streamed with bounded memory: PostgreSQL filters afterwards.

```sql
-- Number of stops per municipality: an online GeoJSON joined to a real table
select c.nom, count(*)
from public.arrets_bus a
join public.communes c on c.code = a.code_commune
group by 1
order by 2 desc;

-- A filter
select id, nom from public.arrets_bus where code_commune = '69123';

-- For the application: a view that reads with the caller's rights
create view public.arrets_lecture with (security_invoker = true) as
  select id, nom, geom from public.arrets_bus;
grant select on public.arrets_bus to authenticated;
grant select on public.arrets_lecture to authenticated;
```

| Rule | Why |
| --- | --- |
| Served like a view, read-only | Since 0.70: a file at a URL is readable by everyone, a Storage file by whoever you choose at creation (all, signed in, nobody). Optional per-user filter; a write gets 405. See “Remote and linked tables: like views”. |
| Internal addresses refused | Private network, localhost, link-local, NAT64, the engine or another project: refused at save time, on every reload and on every test. `poad-files` connects to the verified address and re-checks every redirect: it can only read the declared file. |
| Storage file | Read by `poad-files` with a link valid for that file only, requested from poad on every read, kept in memory, never written to the database, a migration or a log; the bucket stays private. |
| Read on every request | A large file or a slow URL makes the request slow: `statement_timeout` stops it like any other. For an indexed copy, choose a synced source instead. |
| No credential | A public URL or a Storage file only, for now. |

In the logs, connecting, removing, tests and read errors carry the `source_name` attribute: `poad logs meta source=arrets_bus`, never with the signed URL or its parameters. The “Test access” button in the Sources screen re-runs the check and reads one row through PostgreSQL; `poad source test arrets_bus` does the same.

## Remote and linked tables: like views

Since engine 0.70, a remote table (file) or a linked table (another database) behaves like a view: served by the API under its name (REST, OpenAPI, MCP), read-only, to whoever can read it. A single question, “Who can read?”, asked by the wizard at creation and repeated in the source’s API card: all (`anon` and signed-in users), signed in (`authenticated`), or nobody (absent from the API, 403 `not_exposed`). A file at a URL is public by nature: it is readable by everyone without asking; a Storage file and a linked table wait for your answer.

```yaml
api:
  lecture: connectes                     # tous | connectes | personne
  filtre: "owner_email = auth.email()"   # optional: a per-user filter, like an RLS policy
  debit: 30/min                          # optional: per caller; 60/min by default
  pagination: 100                        # optional: maximum rows per call
  delai: 30s                             # optional: 1 s to 120 s; 10 s by default
```

| Rule | What happens |
| --- | --- |
| Read-only | `POST`, `PATCH` and `DELETE` get 405: the data lives elsewhere, poad doesn’t write it. |
| Per-user filter | Optional (“Filter per user” in the API card): a SQL condition on the columns, checked by Postgres before it is set. The table is then read only through its protected view, which applies the filter on every call. |
| Rate | Per resource and per caller (the user, otherwise the role): 60 calls per minute by default; beyond that, 429. A remote table often re-reads its whole file: this is the origin’s safeguard. |
| Timeout | 10 s by default, instead of the role’s; when exceeded, 504 `remote_timeout`. Configurable from 1 s to 120 s (“Safeguards” in the API card). |

```bash
curl "$POAD_URL/rest/v1/arrets_bus?select=id,nom&code_commune=eq.69123" -H "apikey: $POAD_ANON_KEY"
```

> **Where the setting is written**
> In the source’s declaration: `poad/sources/<nom>.yaml` for a project in git, the console’s database otherwise. So it follows the source from one environment to another.

## Relations without a foreign key

Postgres refuses a foreign key to a foreign table or from a view. A declared relation takes its place for the API: `gares.code_commune → communes.code`, between tables, views, remote and linked tables, followed both ways by `include` (and `select=*,commune(*)`). Nothing is enforced: a value without a match blocks no write. You manage them in the Tables screen, “Relations” button: the list of those leaving the table and those arriving at it, adding (column → table.column), removing, suggestions based on names, types and a sample of values, and an on-demand check for broken links (“12 gares point to a missing commune”).

| Column of… | Where the relation is kept |
| --- | --- |
| A source (remote, linked or copied table) | In `relations:` of `poad/sources/<nom>.yaml`: the table is recreated from this file. |
| A project table or view | In the column’s comment, `@poad {"relation": …}`, written by a migration in `poad/migrations` (created and applied right away): it follows the table’s renaming and goes away with the column. |

```yaml
relations:
  - colonne: code_commune
    vers: public.communes.code
    nom: commune             # optional: the name in include and select=*,commune(*)
```

```sql
comment on column public.releves.code_commune is
  '@poad {"relation": {"to": "public.communes.code", "name": "commune"}}';
```

The database diagram draws foreign keys as solid lines and declared relations as dotted lines.

## Upgrading from 0.69 to 0.70

Nothing opens up silently during the upgrade. A remote or linked table already exposed in 0.69 keeps its exposure, its roles and its filter. A table that was private in 0.69 (without an `api` block) stays private: poad writes `lecture: personne` in its declaration, and the API card points it out; choose who can read it to serve it. A table created afterwards follows the 0.70 rule: a file at a URL is readable by everyone, a Storage file and a linked table by whoever you choose.

| In 0.69 | After the upgrade |
| --- | --- |
| Exposed (`api: { expose: true, roles: … }`) | Unchanged. |
| Private (without an `api` block) | Private, `lecture: personne` written in its declaration. |
| Not created yet | The 0.70 rule: a file at a URL, readable by everyone; otherwise, the answer to “Who can read?”. |

## Import a file: the formats

The Sources screen reads a URL or an uploaded file and stores it in a table, once or at regular intervals. The format is recognized automatically, from the extension, the declared type or the content; the “New source” wizard sums up in one line what it detected, keeps manual settings in “Advanced options” (collapsed by default) and shows the first rows before writing `poad/sources/<table>.yaml`.

| Format | One table row is… | Options (block of the same name in origin) |
| --- | --- | --- |
| JSON, GeoJSON, JSONL | an element of the rows array, a Feature, a line of the file | `root` (JSON): where the array is |
| CSV | a line after the header | `csv`: `delimiter`, `header`, `encoding` |
| ICS (calendar) | an event (VEVENT): `uid`, `summary`, `dtstart`, `dtend`, `all_day`, `location`, `rrule`… | `ics: { expand: { until: "2027-12-31" } }`: one row per occurrence of a recurring event |
| XLSX, ODS (workbooks) | a row of the sheet, below the header row | `xlsx: { sheet: "Feuil1", header: 3 }`: sheet by name or position (otherwise the first one with rows, written in the declaration), header row (otherwise guessed) |
| XML (RSS, Atom…) | a repeated element (`item`, `entry`): attributes as `@nom` | `xml: { records: "channel/item" }`; RSS and Atom are recognized automatically |
| KML, KMZ | a Placemark: `name`, `description`, `folder`, `geometry`, then its extended data | none |
| GPX | a waypoint, a route or a track: `kind`, `name`, `geometry` | `gpx: { kinds: [trk] }`: tracks only |
| TopoJSON | a geometry object of a topology object: its properties, `geometry` | `topojson: { object: regions }` (otherwise the first) |
| Shapefile (.zip archive) | a record: its attributes (.dbf, encoding from the .cpg), `geometry` in the .prj projection | `shapefile: { layer: communes }`: the .shp to read if the archive has several |
| GeoPackage | a row of the layer: its columns, `geometry` in the layer’s SRID | `gpkg: { layer: … }` (otherwise the only one, or the first) |
| FlatGeobuf | a feature: its properties, `geometry` | none |
| Parquet | a row of the file | none |

A calendar declared for a rolling year, with recurrences expanded:

```yaml
name: agenda
mode: synchronized
origin:
  kind: rest
  url: https://www.exemple.fr/agenda.ics
  format: ics
  ics: { expand: { until: "2027-12-31" } }
table: public.agenda
key: [uid, instance]
columns:
  uid: { type: text }
  instance: { type: timestamptz }
  titre: { type: text, from: summary }
  debut: { type: timestamptz, from: dtstart }
  lieu: { type: "geometry(Point, 4326)", from: geo, transform: geojson }
refresh:
  every: "0 4 * * *"
```

- Times: a time with a time zone (TZID, Outlook’s Windows name, the file’s VTIMEZONE) arrives in UTC, `2026-12-24T19:30:00Z`; an all-day event keeps its date only.
- Workbooks: dates are real dates, a formula gives the value computed by the spreadsheet, a merged cell repeats its value. `.xls` files are not read: save the file as `.xlsx`.
- Geometries (KML, KMZ, GPX, a calendar’s `geo`): two-dimensional GeoJSON, to load with `transform: geojson` into a `geometry` column.

> **A single reader**
> These formats are read by the “read” step of the source’s flow, including for the wizard’s preview: what you see is what the sync will load. The preview appears in the flow history (`echantillon-…`) and its lines in the logs.

> **Refused files**
> An XML with a DOCTYPE declaration (entities), an archive with abnormal compression (more than 200 times), that exceeds 1 GiB decompressed per file or contains more than 10,000 files: the step fails with a message, nothing is loaded.

## Up-to-date types

`poad gen types` writes your database’s TypeScript types. With them, table, column and relation names autocomplete in the editor, and a typo becomes a compile error.

```typescript
import type { Database } from './types/database';

const poad = createClient<Database>(url, ANON_KEY);
```

## In the console

- Database › Tables
- Database › RLS policies
- Database › SQL functions
- Database › Triggers
- Database › Migrations

### New table

**Database › Tables › New table** takes a list of fields: name, type, Required, simple default. The `id` key is created automatically, and everything goes out in a single migration, with a commit “Table prets : créée (4 champs)” (the message is in French). Links, choices and position are added afterwards with **+** in the grid. The MCP tool `db_create_table` accepts `fields` too.

A table’s **Constraints** tab sets the message the user sees when a constraint refuses a write: see [Errors](https://docs.poad.io/0.94/en/erreurs/).

## Change a field

Database › Tables, Fields button, then the pencil of a field: its type, required, unique, its default value, or a link to another table. Before saving, the console reads the table: if some values do not fit the new type (“abc” in a number, a link to a missing row), nothing changes and you see those rows. Fix them, or choose to empty them: only the ones shown. The change becomes a migration; replayed elsewhere, it stops on a value nobody has seen.
