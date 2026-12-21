# Assistants (MCP)

> The project has its own MCP server: an assistant such as Claude Code, Claude Desktop or Cursor reads the database structure, the data and the logs there, and can write a migration, with a token that you give it and can revoke.

*The token picks the tools (scopes) and the role: RLS applies to everything the assistant reads and writes.*

- Assistant — Claude Code, Cursor…
- MCP token — scopes, expiry
- Role — anon, user, mcp
- Project — data, logs…

## Creating a token

In **Project › MCP**, “New token”. One token per assistant or per person: it can be revoked on its own, without affecting the others. It is shown only once; the project keeps only its fingerprint.

| Role | What the token sees |
| --- | --- |
| Visitor (anon) | What a visitor without an account can read and write: your `to anon` RLS policies. |
| A user | What this user sees: `auth.uid()` is their identifier. |
| mcp role | Nothing at first. You give it exactly what it needs: `grant select on public.tickets to mcp` and a `to mcp` policy. |

| Scope | Tools |
| --- | --- |
| schema:read | schemas, tables, columns, policies, migrations; no data |
| data:read · data:write | read, count; insert, update, delete rows, always with a filter |
| migrations:write | a migration applied and written to `poad/migrations`, to be committed to git |
| functions:read · functions:invoke | list and read functions; call them on behalf of the role |
| flows:read · flows:run | read flows and their runs; start a flow through its client trigger |
| connections:run | the actions of the project’s connections, one `<connexion>__<action>` tool per action (plus `list_connection_actions` and `run_connection_action`): the call goes through the engine egress, the secret stays invisible |
| logs:read · storage:read · variables:read | logs; files (with RLS); variable names, never a private value |
| sql | free SQL with admin rights, without RLS |
| dev (Development profile) | the whole API of the project and its branch, each capability with its own tool: connections (create, test, OAuth, catalog), sources (API tables and poadPipe connectors, remote files, linked databases, synchronized tables), transformations, flows (write, run), storage (write, delete), users, login providers, email templates and sending, RLS policies, roles, enums, triggers, published API, fronts (the poadApps), usage, infrastructure (read-only), GraphQL schema; `call_api` as a fallback. A secret you provide is written, never returned. Only exception: creating an MCP token |

> **What stays in the console**
> Growing the disk or changing the engine size (irreversible or billed), creating an API key or an MCP token (shown only once), changing the storage provider: the assistant can read the infrastructure (`get_infrastructure`), not change it.

> **The sql scope opens the whole database**
> It is never granted by default. Keep it for a trusted assistant, on a database you can restore; to change the structure, migrations:write is enough and leaves a trace in git.

## Changing a token’s rights

In the MCP screen, “Edit” on the token’s row: its name, its scopes, its expiry. The token stays the same, nothing to paste again in the assistant: the server reads its rights again on every call, so the change applies from the next call.

| Change | What is required |
| --- | --- |
| Remove a scope, shorten the expiry, rename | Nothing: it is immediate. |
| Add a scope, extend or remove the expiry | A confirmation: the assistant’s rights grow. |
| Add sql | The same confirmation as at creation: type “sql”. |
| Change the role or the user | Not possible: create a new token, then revoke this one. |

The role is the identity under which the token reads and writes (RLS applies to it), and everything it has already done is filed under that identity in the logs: changing it silently would mix two identities under the same token.

The token’s page shows its “Rights history”: each change, its author, its date, what changed. It is never erased. Each change also writes a line to the logs, under the `meta` service: before, after, who; never the token.

```bash
poad logs meta since=1d grep="jeton MCP"     # today’s rights changes
```

The token also acts with the project rights of the person who created it: a merge into a protected branch requires that person to be an Integrator. Its SQL goes through the `poad_sql` role, like the SQL editor: owner of your objects, not a superuser, and the vault is never read back ([Database](https://docs.poad.io/0.93/en/base-de-donnees/)).

## Connecting an assistant

At creation, the screen gives the configuration ready to paste, with the project address and the token. For Claude Code:

```bash
claude mcp add --transport http poad-local-54321 http://localhost:54321/mcp/v1 --header "Authorization: Bearer <jeton>"
```

For Cursor, in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "poad-local-54321": {
      "url": "http://localhost:54321/mcp/v1",
      "headers": { "Authorization": "Bearer <jeton>" }
    }
  }
}
```

> **A token, never a project key**
> The server refuses the anon and service_role keys: only an MCP token opens it. A revoked or expired token is refused at once.

## Signed calls

The MCP server signs each of its calls to the admin API with a secret of its own engine, drawn at each start and never shown. A call that claims to come from the MCP without a valid signature, or signed more than 60 seconds ago, is refused with 401 `mcp_signature_invalid` and traced in the logs. The service_role key can therefore no longer act on behalf of the person who created an MCP token. Nothing to change on the agent side.

```bash
poad logs meta event=mcp_signature_invalid     # the refused calls
```

Tool results mask secret values, but never identifiers (`…_id`, `prefix`, `last4`) nor error codes.

## Following what the assistant does

Each call writes a line to the logs, under the `mcp` service: the tool, the token name, its role, the duration and the result. Never the token, nor the argument values.

```bash
poad logs mcp since=1h                    # calls from the last hour
```

A dry run never writes: `dry_run`, `check_only` or `preview` return what would change and the warnings, with no write at all (`front_save` accepts `dry_run` with one page or a whole definition). A refused call has written nothing; if an error comes after a write already made, the answer says so (`written`) and a `tool_error_after_write` line goes to the logs.

A page reserved to signed-in users, inspected as anonymous, answers `needs_login: true` and marks its stores “not loaded: sign-in required”, with or without a screenshot.

## Chaining tools: Code Mode

Since engine 0.90.5, the assistant can write a short script that chains the tools inside an engine sandbox (`run_code`), with its token’s rights: one call instead of dozens, and far fewer tokens. See [Code Mode (MCP)](https://docs.poad.io/0.93/en/code-mode/).

## In the console

- Project › MCP
- Database › RLS policies
- Delivery › Logs
