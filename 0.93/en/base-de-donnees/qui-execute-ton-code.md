# Who runs your code

> Triggers, migrations, imports, tests, the data editor and SQL steps of flows run under a role that never reads the vault: what is allowed, what is refused, what changes in a trigger.

All the code you write for a project runs under a role that **never reads the vault**: not the secret variables, not the connection keys, not the authentication signing keys, not the session tokens. Only poad’s own code uses it, to run your functions, flows and connections.

## What never reads the vault

- Your trigger functions, whoever writes the row (API, authentication, storage, console).
- Your migrations, whether they go through `poad migrate`, a deploy, the console or the assistant.
- The SQL editor, the SQL import, the console’s data editor and the MCP tool `db_execute_sql`.
- SQL tests (`poad test`).
- File imports, seeds and SQL authentication hooks.
- SQL steps of flows: each one runs under a short-lived role, never as a superuser.

Reading the vault is refused (`secret_read_refused`, 403), even in disguise (`execute 'va' || 'ult…'`). Your secrets are used by reference, `{{ vars.NAME }}`: in a function (`env.NAME`), a flow, the header of an external API. See [Variables and connections](https://docs.poad.io/0.93/en/variables-et-credentials/).

## What a migration can do

- `create extension` for an extension of the list: PostGIS, pgRouting, pgvector, pg_trgm, pg_cron, pg_net, pg_partman… The others (file_fdw, dblink, plpython…) are refused.
- `create extension postgis` without `with schema` installs it in the `extensions` schema, as before, and `geometry` is found without a prefix. `with schema public` is respected.
- A trigger on `auth.users`, whose function is in `public` or a schema of your project (the classic `handle_new_user`).
- A policy on `storage.objects`.
- The project’s roles: they are declared in a migration, no longer in the SQL editor.
- `pg_cron` jobs.
- `CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER TYPE … ADD VALUE`: one per file, applied apart.
- What a migration creates in `public` gets the project’s default privileges (anon, authenticated, service_role), like a table created in the SQL editor; a `GRANT` or `REVOKE` written in the migration replaces them. A migration can also add a table to realtime.

```sql
create extension if not exists postgis;   -- goes to the extensions schema
create extension if not exists pg_cron;

create function public.handle_new_user() returns trigger
language plpgsql as $$
begin
  insert into public.profils (id, email) values (new.id, new.email);
  return new;
end $$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();

create policy "everyone reads avatars" on storage.objects
  for select to authenticated using (bucket_id = 'avatars');

select cron.schedule('purge-brouillons', '0 3 * * *', 'delete from brouillons where cree_le < now() - interval ''30 days''');
```

## In a trigger

A trigger function of your project runs as the project’s role (`poad_sql`), not as whoever writes the row:

- `current_user` is `poad_sql`, no longer `authenticated` or `anon`.
- **RLS does not apply**: what the function writes in other tables bypasses their policies. Check for yourself what it is allowed to do.
- To know who writes, read `auth.uid()` and `auth.role()`: they come from the request.
- On a version upgrade, the warning `poad_trigger_reads_current_user` names each existing trigger that reads `current_user`, `session_user` or `current_role`.

```sql
create function public.noter_auteur() returns trigger
language plpgsql as $$
begin
  new.auteur := auth.uid();   -- not current_user
  return new;
end $$;
```

## A SECURITY DEFINER function that read the vault

A `SECURITY DEFINER` function of your project belongs to the project’s role: if it read a secret from the vault, it no longer can (warning `poad_definer_lowered` on upgrade). Store the value in a secret variable and pass it with `{{ vars.NAME }}` where it is used: a function, a flow, the header of an [external API](https://docs.poad.io/0.93/en/api-externes/). An SQL authentication hook no longer reads the vault either (`hook_failed`, code 42501).

## Refusals

| Code | When |
| --- | --- |
| `secret_read_refused` | Your code reads the vault: data editor, import, free SQL (403). |
| `migration_psql_command` | A migration line starts with a psql command (`\c`, `\i`, `\!`): refused before anything is applied. A migration does not switch databases. |
| `system_table_alter_refused` | A default value, constraint, index, rule or type of your project on a poad table, or dropping one of its objects. |
| `system_trigger_refused` | A trigger of your project on a poad table that calls a function of poad or of an extension. |
| `cron_job_owner_refused` | A `pg_cron` job created on behalf of another role: it always runs under the migrations role. |
| `migration_apart_refused` | A file applied apart (`CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER TYPE … ADD VALUE`) that holds anything else. |

A trigger your project put on a poad table is removed with `select poad.drop_system_trigger('auth.users', 'name');`. Every refusal is in [poad logs](https://docs.poad.io/0.93/en/journaux/), with its code.
