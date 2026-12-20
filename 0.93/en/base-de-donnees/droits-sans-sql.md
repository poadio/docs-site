# Rights without SQL

> Who reads, creates, updates and deletes what, set in a matrix: poad writes the RLS policies, as a migration.

In **Database › RLS policies**, a table opens as a **Matrix**: one row per role (Visitor = `anon`, Signed in = `authenticated`), one column per action (Read, Create, Update, Delete). Each checked cell has its scope; **Save** writes a migration in `poad/migrations` (shown in Changes, reversible with Go back to…). The **List** view shows the policies as they are in the database.

## Scopes

| Scope | The row is allowed if… | SQL written |
| --- | --- | --- |
| All | always | `true` |
| Own rows | the author column is the user | `auteur_id = (select auth.uid())` |
| Own group | the user is a member of the row’s group (direct link to a membership table) | `projet_id in (select private.groupe_…())` |
| Condition… | the condition set in the Logic panel is true | the compiled formula |

Create and Update always get a `WITH CHECK`: nobody can write a row they would not be allowed to see. The user is read once per query (`(select auth.uid())`), never for each row.

## Conditions

“Condition…” opens the Logic panel, in Steps or Formula view, with the table columns and the `user` object. The formula is the same as in apps and flows; poad compiles it to SQL.

```text
= user.email_verified and (user.email_domain = 'masociete.fr' or user.organization_id = organisation_id)
```

A condition can also call a SQL function of the project by its name: `est_gestionnaire()`, `gere_materiel(materiel_id)`, or `auth.uid() = user.id`. Completion offers the project’s functions. With no argument written, each argument is linked on its own: to the row’s column with the same name (`p_objet_id` → `objet_id`), otherwise, for a uuid argument, to the signed-in user (`auth.uid()`). The former `fn.est_gestionnaire` form is still accepted.

For a rule that reads another table (“their profile is a manager”), write the function first, as a [named query](https://docs.poad.io/0.93/en/base-de-donnees/requete-nommee/) or in SQL, then call it by its name in the condition.

- A function left out is shown with its reason, never hidden: `authenticated` cannot execute it (`GRANT EXECUTE … TO authenticated`), it returns several rows, or several versions share its name. poad’s internal functions are never offered.
- A function called with no column of the row (`est_gestionnaire()`, `seuil(3)`, `peut_voir(auth.uid())`) is evaluated once per query: poad writes it `(select …)`, like `auth.uid()`. A function that receives a column (`gere_materiel(materiel_id)`) runs for every row: prefer a condition on an indexed column then.
- On its own, an equality between a column and a value of the same type (`emprunteur_id = user.id`, written `emprunteur_id = (select auth.uid())`) uses the column’s index: remember to index the columns your conditions compare; the **Missing index** check reminds you. A “function OR own rows” condition (`est_gestionnaire() or emprunteur_id = user.id`) is still a full scan of the table, now fast: the function is computed only once (a few milliseconds instead of 847 on 50,000 rows).
- Cancelling a condition always puts the cell back as it was.
- “Own rows” is also offered when the key leads to a profiles table whose key references `auth.users`, whatever that table is called.

## The User object

One name per notion, everywhere: `user.<name>` in a formula, `auth.<name>()` in SQL.

| Value | SQL | What it is |
| --- | --- | --- |
| `user.id` | `auth.uid()` | the id of the user |
| `user.email` | `auth.email()` | their address |
| `user.email_verified` | `auth.email_verified()` | address confirmed (read from the table) |
| `user.email_domain` | `auth.email_domain()` | domain of the address, only once confirmed |
| `user.phone` | `auth.phone()` | their phone |
| `user.is_anonymous` | `auth.is_anonymous()` | anonymous session |
| `user.provider` | `auth.provider()` | sign-in provider (email, google…) |
| `user.mfa` | `auth.mfa()` | signed in with a second factor |
| `user.organization_id` | `auth.organization_id()` | their organization (app_metadata, read from the table) |
| `user.organization_ids` | `auth.organization_ids()` | all their organizations |
| `user.attributes` | `auth.attributes()` | attributes set by an admin (app_metadata.attributes) |
| `user.created_at` | `auth.created_at()` | account creation date |
| `user.signed_in_at` | `auth.signed_in_at()` | start of the session |
| `user.session_age` | `auth.session_age()` | age of the session |
| `user.is_server` | `auth.is_server()` | call from the server (service_role) |
| `user.request_id` | `auth.request_id()` | the current request, the same id as in the logs |
| `user.app` | `auth.app()` | the app (front) the session was opened from; null otherwise, never read from a header |
| `user.team_role`, `user.groups` | `auth.has_role()`, `auth.in_group()` | coming soon (Team roles) |

> Never `user_metadata` in a right: the user writes it. Role, groups and organization are read from the table (`app_metadata`, set by an admin), never from the token: removing one applies at once.

## Always require

Above the matrix, “Always require” rules add to all the others, for every role (`RESTRICTIVE` policies): for example “supprime_le is empty”.

## Hand-written policies

A policy the matrix does not recognise stays as it is: its cell shows “Condition” and the **hand-written** badge. Changing it asks for confirmation; nothing is rewritten silently.

## Checks

- **RLS enabled**: the switch of the table.
- **Missing index**: a column read by a policy without an index; **Create index** adds it.
- **Loop avoided**: a policy that would read its own table (error 42P17) goes through a `security definer` function of the `private` schema, outside the API; an existing loop is fixed in one click.
- **WITH CHECK added**: automatic on Create and Update.
- **Automatic author**: the column gets `auth.uid()` at creation and never changes afterwards (trigger `poad.auto_author`).

## Generated SQL

```sql
create policy "taches : lire son groupe" on public.taches
  for select to authenticated
  using (projet_id in (select private.groupe_membres_projet_projet_id()));

create policy "taches : créer ses lignes" on public.taches
  for insert to authenticated
  with check (auteur_id = (select auth.uid()));

create policy "taches : toujours exiger" on public.taches
  as restrictive for all to public
  using (supprime_le is null) with check (supprime_le is null);
```

## New table: tracking columns

**Database › Tables › New table** offers `created_at`, `created_by` (automatic author, indexed), `updated_at` / `updated_by`, `organization_id` (only when users have an organization) and `request_id`. On `created_by`, the matrix offers “Own rows” right away.

## Assistants (MCP)

`db_rls_matrix` reads and writes the matrix, `auth_user_values` lists the user values, `db_create_table` creates a table with its tracking columns.

## Logs

```bash
poad logs meta event=rls_matrix_saved table=taches
poad logs meta event=rls_matrix_refused
```
