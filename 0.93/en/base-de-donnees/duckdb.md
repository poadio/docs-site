# DuckDB (pg_duckdb)

> DuckDB inside Postgres: fast analytical queries, and cold data archived as compressed Parquet in the project Storage, read or loaded back on demand.

## Turn it on

pg_duckdb ships in the engine image (version 1.2.2, MIT license) but is not installed in your database. A migration turns it on; it then shows in “Base de données › Extensions” and in the MCP tool `db_list_extensions`.

```sql
create extension if not exists pg_duckdb with schema extensions;
```

## Who can use it

| Role | DuckDB | Server files | URLs | DuckDB extensions |
| --- | --- | --- | --- | --- |
| anon, authenticated, service_role, project roles | no (“DuckDB execution is not allowed”) | no | no | no |
| member of `poad_duckdb` (none by default) | yes, RLS applies | no | no | no |
| administration (console, MCP, migrations) | yes | exchange folder only | no | no |

API roles never run DuckDB: pg_duckdb functions are not API routes, and calling them in SQL is refused. No DuckDB extension is downloaded (parquet, json, icu and httpfs are already in the library) and DuckDB calls no address. A query run by DuckDB reads Postgres tables with the rights and RLS policies of whoever runs it.

> Only grant `poad_duckdb` to an API role if you know why. And do not turn `duckdb.force_execution` on for the whole database: keep it for an analysis session.

## Analytics

```sql
-- Analytics: DuckDB reads the table, the caller's RLS applies
set duckdb.force_execution = on;
select capteur, avg(valeur), count(*) from public.mesures group by capteur;
reset duckdb.force_execution;
```

## Cold data as Parquet

The safe path goes through the engine: it writes the Parquet file (zstd by default), puts it in a bucket of the project, then deletes it from its disk. Never direct access to the Storage disk, never a URL given to DuckDB. Every export, read and restore goes to the log sink (`poad logs meta event=duckdb_export`), with the table, bucket, path, rows and duration.

```text
db_duckdb_export_parquet  { table: "public.mesures", bucket: "archives", path: "mesures/2025.parquet" }
db_duckdb_read_parquet    { bucket: "archives", path: "mesures/2025.parquet", limit: 20 }
db_duckdb_restore_parquet { table: "public.mesures", bucket: "archives", path: "mesures/2025.parquet" }
```

The same operations are routes of the admin API (`/meta/v1/duckdb/export`, `/read`, `/restore`, service_role key). To serve a Parquet file to your users, declare a remote table on that file ([Base de données](https://docs.poad.io/0.93/en/base-de-donnees/)): the API serves it like a view, to whoever may read it.
