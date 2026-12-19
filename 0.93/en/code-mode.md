# Code Mode (MCP)

> An assistant writes a short script that chains the MCP server’s tools inside the engine, with its token’s rights: one call instead of dozens, and far fewer tokens.

*One call: the script runs in an engine sandbox, calls the tools with the token’s rights, and only its result comes back.*

- Assistant — writes a script
- run_code — a single MCP call
- Sandbox — throwaway workerd, no network
- Token’s tools — scopes, role, RLS
- Result — only what the script returns

With classic tool calls, the assistant takes one turn per step and reads every result. In **Code Mode**, it writes a short script that chains the calls and reads only what the script returns: fewer turns, far fewer tokens. To compute 50 orders, 51 calls (about 5,900 tokens) become one (about 110). Available since engine 0.90.5 (MCP server 0.16.0).

## Run a script: run_code

```typescript
const { tables } = await tools.db_list_tables({ fields: ["name"] });
const out: Record<string, number> = {};
for (const t of tables) out[t.name] = await data.from(t.name).count();
return out;
```

The script is the body of an `async` function, in TypeScript or JavaScript: `await` anywhere, then `return`. It finds these, already bound to the caller’s MCP token (its scopes, its role and RLS):

| Name | What it gives |
| --- | --- |
| `tools` | every tool of the token, typed; a failure throws `PoadToolError` (`code`, `message`, `hint`) |
| `data` | `from(table)`, `.find(filter)`, `.select(…)`, `.order(…)`, `.limit(n)`, `.count(filter)`, `.insert(rows)`, `.update(filter, values)`, `.delete(filter)`, `graphql(query, variables)` |
| `storage` | `list(bucket, prefix?)`, `read(bucket, path)`, `write(bucket, path, text, type?)`, `remove(bucket, paths)`, `signedUrl(bucket, path)` |
| `flows` | `run(name, input)`, `get(runId)` |

```typescript
const table = await tools.db_describe_table({ table: "notes" });
const open = await data.from("notes").find({ done: false })
  .select("id", "title").order("id").limit(10);
```

The types are in the `poad://types/run_code.d.ts` resource. The result:

```json
{
  "result": { "m_clients": 150, "m_commandes": 300 },
  "logs": [{ "level": "info", "msg": "…" }],
  "duration_ms": 44,
  "tool_calls": 9
}
```

On failure, the error is structured and keeps the console lines written before it: `timeout`, `script_error` (with the stack), `compile_error`, `sandbox_error` (memory), `too_many_calls`, `output_too_large`, or a tool’s code (`scope_missing`, `not_found`…).

> **The token’s rights, nothing more**
> The script sees no key and no token: its calls carry a short-lived capability it cannot read, which the MCP server ties to the caller’s token. A token acting for a user reads only the rows RLS allows; a tool outside its scopes is refused (`scope_missing`).

## Limits

- One throwaway workerd per run, the same engine as the project’s functions, killed at the end or on timeout: an infinite loop blocks nothing else.
- 10 s by default, 30 s at most (`timeout_ms`); 128 MB of memory; 4 scripts at once per project; 200 tool calls per run.
- No network (`fetch`, sockets and WebSocket refused, Postgres included), no Node (`process`, `require`, modules, files). `run_code` cannot call itself.

## Logs

```bash
poad logs mcp tool=run_code     # the call and every console.* of the script
poad logs request=<id>           # plus every tool call made by the script
```

## Measurements

Three real tasks on an 8-table database (engine 0.90.2 versus MCP server 0.16.0, local project, 7 Dec 2026). Tokens estimated at 4 characters per token, counting what the model writes and reads. Each classic call also costs a model turn, a few seconds; run_code adds about 20 ms.

| Task | Mode | Calls (turns) | Estimated tokens |
| --- | --- | --- | --- |
| Count the rows of every table | before 0.90.5 | 10 | ~980 |
|  | classic tools | 10 | ~235 |
|  | `run_code` | **1** | **~116** |
| Tables under RLS without a policy | before 0.90.5 | 2 | ~1,580 |
|  | classic tools | 2 | ~590 |
|  | `run_code` | **1** | **~112** |
| Compute the gross total of 50 orders | before 0.90.5 | 51 | ~5,900 |
|  | classic tools | 51 | ~4,780 |
|  | `run_code` | **1** | **~107** |

The tool list gets shorter, even though every tool now carries an output schema:

| `tools/list` (development token) | Tools | Characters | Estimated tokens |
| --- | --- | --- | --- |
| before (mcp 0.15.1) | 143 | 119,540 | ~29,900 |
| mcp 0.16.0 | 147 | 115,445 | ~28,900 |

## Find a tool

`tools_search { query: "count rows" }` returns the closest tools (name, family, summary). With `detail: "full"`, it adds their notes, schemas and TypeScript signature; `family: "flow"` lists one family. Tools are grouped by family: `db_`, `storage_`, `flow_`, `function_`, `auth_`, `logs_`, `front_`…

## Your own sandbox

If your client already runs code (Cloudflare Code Mode, Anthropic code execution…), it finds the server’s typed API in its resources:

| Resource | Content |
| --- | --- |
| `poad://types/tools.d.ts` | every tool of the token, with its input and output types |
| `poad://types/<family>.d.ts` | a single family (`db`, `flow`, `storage`…) |
| `poad://types/run_code.d.ts` | what a `run_code` script finds |
| `poad://code/client.ts` | `createPoadTools({ url, token })`, a ready-to-import client |

```typescript
import { createPoadTools } from './client';

const poad = createPoadTools({
  url: 'https://example.com/mcp/v1',
  token: process.env.POAD_MCP_TOKEN!,
});
const { rows } = await poad.db_select_rows({ table: 'notes', limit: 5 });
```

## Compact results

- Every tool describes its output (`outputSchema`), and the result always follows it.
- Lists take `limit`, `cursor`, `fields` and `filter`.
- A result that is too long is cut (`_cut`); the full result stays readable as a resource (`poad://results/<id>`).
- An error gives `code`, `message`, `hint` and `request_id`.

> **After an engine upgrade**
> Restart your MCP client (Claude Code, Cursor…): otherwise it keeps the old tool list. The old names (`select_rows`, `list_tables`…) still work, but they are deprecated.

Create and connect the token: [Assistants (MCP)](https://docs.poad.io/0.93/en/assistants/).
