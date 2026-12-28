# Named query

> A SQL query with :parameters becomes a function served as RPC; Postgres deduces the types.

In **Database › SQL functions › New function**, the **Query** choice starts from a query (**SQL** keeps the assisted form and the full definition). Each `:name` becomes a parameter.

```sql
select c.id, c.total, c.passee_le
from commandes c
where c.client_id = :client
  and c.passee_le >= :depuis
order by c.passee_le desc
```

## Deduced

Everything comes from Postgres (prepare / describe, then the plan), never from a guess:

- **Parameters** and their types;
- **Result**: the columns and their types;
- **Nature**: read only (`stable`) or writes (`volatile`), RLS applied on every table read, always `security invoker`;
- **Address**: `POST /rest/v1/rpc/<name>`, to copy.

## Try, Generated SQL, Usages

**Try** runs the query as a chosen user (or as a visitor), with their RLS, in a transaction always rolled back: nothing is written. **Generated SQL** shows the function; **Usages** the apps, flows, functions and tests that call it.

```sql
create or replace function public.commandes_recentes(client uuid, depuis date)
returns table (id uuid, total numeric, passee_le timestamptz)
language sql stable security invoker set search_path = ''
as $$
  select c.id, c.total, c.passee_le
  from public.commandes c
  where c.client_id = client and c.passee_le >= depuis
  order by c.passee_le desc
$$;
grant execute on function public.commandes_recentes(uuid, date) to authenticated;
```

**Create function** writes it as a migration in `poad/migrations`; the original query is kept in its comment.

```typescript
const { data } = await poad.rpc('commandes_recentes', { client: 'b9…', depuis: '2026-11-01' });
```

## Assistants (MCP)

`db_named_query`: `describe`, `try`, `create`, `usages`. It is then called with `project_call_api` (`POST /rest/v1/rpc/<name>`).

## Logs

```bash
poad logs meta event=named_query_created
poad logs meta event=named_query_tried function=commandes_recentes
```

> Never the query text, a parameter value or a result row in the logs.
