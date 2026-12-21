# Flows

> A flow chains steps together: call a service, query a database, run a job in a container, decide based on a result. It starts from a trigger, and each step reads what the previous ones produced.

*A trigger starts the flow. Each step reads the input and the outputs of the steps before it.*

- Trigger — manual, webhook, application, schedule
- Input — {{ input.dossier }}
- Step — connector, function
- If — two branches
- Result — output of the last steps

## Building a flow

In the Flows screen, “New flow” opens the editor. You drag steps onto the graph and connect them. Clicking a step opens its settings. The flow is saved in `poad/flows/<nom>.json`, which is stored in git.

| Step | What it does |
| --- | --- |
| Trigger | The starting point. A flow can have several. |
| Connector | A ready-to-use job, run in its own container: HTTP request, PostgreSQL, media analysis, custom image. |
| Connection | An action of a service plugged in from the External services screen: create a Todoist task, a Notion page, list Airtable records, generate text with an AI… |
| Function | Calls a function of the project. |
| If, Switch | Chooses a branch based on a value. |
| For each | Repeats steps for every item of a list. |
| Set, Merge | Prepares values, joins branches. |

- In the step search, **Enter** places the first suggested step.
- Renaming a step updates the expressions that read it (`{{ steps.<name>… }}`).
- The “On each new row or change” template starts from a Database write trigger.

## Six ways to start a flow

| Trigger | Who starts it | How |
| --- | --- | --- |
| Manual | You | “Run” button, or `poad flow run <nom>`. |
| Webhook | Another system | A `POST` call to the flow’s address, with its token. |
| Application | A user | `poad.flows.run()` from client-js. |
| Schedule | The clock | On certain days at fixed times, or at a regular interval. |
| File upload | Storage | A file written to a bucket of the project (and, optionally, under a prefix). |
| Database write | A row inserted or updated | In a table of the project; the user of the request that wrote it follows the flow. |

A flow that starts on its own has an “Enabled” switch. When disabled, it no longer starts from a webhook, an application or a schedule, but can still be run by hand. The switch is written in the flow’s file, `"enabled": false` in `poad/flows/<name>.json`: the console and the MCP put it there, `poad pull` brings it back, and a deploy applies it. Without the key, a new flow is enabled.

## Flow inputs

The input is what the flow receives when it starts. It is read the same way whatever the trigger: the body of a webhook, the object passed by an application and the “Run” form all arrive in `{{ input }}`.

Declare the inputs in the editor, with the “Inputs” button. Each one has a name and a type, can be required and can have a default value.

```json
"inputs": [
  { "name": "dossier", "type": "number", "required": true },
  { "name": "urgent",  "type": "boolean", "default": false }
]
```

- A required input that is missing, or of another type, gets the start refused right away.
- “Run” shows one field per input instead of a JSON text.
- A step that reads an undeclared input is flagged while you type.

> **A scheduled flow starts with nobody there**
> Nobody provides an input to a schedule: every required input must then have a default value.

## Reading a value in a step

In a step’s settings, what is between double curly braces is replaced at run time: a path reads a value, anything else is a formula. It is **the same syntax as in applications** ([Texts and formulas](https://docs.poad.io/0.93/en/textes-et-formules/)): same grammar, same functions, same filters, same messages.

| Expression | What it reads |
| --- | --- |
| `{{ input.dossier }}` | An input of the flow. |
| `{{ steps.infos.duree }}` | The output of a previous step, by its name. |
| `{{ upper(input.nom) }}`, `{{ steps.compter.count * 2 }}` | A formula, `=` optional: anything that is not a plain path. `{{ = … }}` is still accepted. |
| `= concat('lot-', input.dossier)` | The whole value as a formula, in a **value** field (a “Set” value, a function input, arguments, a condition): it keeps its type (number, list, object). In a **text** field (e-mail subject and body, action parameters, a text parameter of a connector), a leading `=` stays text: the computation goes inside `{{ … }}`, as in a page. |
| `{{ steps.relances.items.0.sujet }}` | An item of a list, by its rank (from 0); also written `{{ steps.relances.items[0].sujet }}`. |
| `{{ item }}`, `{{ index }}` | In a “For each” loop: the item of the turn, and its rank from 0. |
| `{{ vars.API_URL }}` | A variable of the project. |
| `{{ trigger.caller.id }}` | The trigger context: who started it, when, with which headers. |
| `{{ execution.id }}` | The identifier of the current run. |
| `{{ project.url }}` | The project’s address, as seen from the step. |

> **A list index: `.0` or `[0]`**
> In a path, both forms are the same: `{{ steps.f.relances.0.sujet }}` reads the same value as `{{ steps.f.relances[0].sujet }}`. In a formula, only `[0]` is accepted, as in applications; the error then suggests the right form.

> **An error suggests the fix**
> JavaScript is refused with the right form: `{{ a && b }}` → “write: {{ a and b }}”, `{{ nom.toUpperCase() }}` → `{{ upper(nom) }}`, a misspelt function or root → the closest one (`{{ step.a }}` → `{{ steps.a }}`). The **Fix** button of the Logic panel applies it.

> **A value that can’t be found stops the step**
> If an expression finds nothing, the step fails with the list of what is missing. A step only reads the steps placed before it in the graph.

## The trigger context

What surrounds the start is not an input. It is read separately, through `{{ trigger }}`: an application therefore can’t pass itself off as someone else by sending a fake field.

| Trigger | What trigger contains |
| --- | --- |
| All | `trigger.kind`: manual, webhook, client, cron or storage. |
| Application | `trigger.caller.id`, `.email`, `.role`, `.roles`, read from the verified token. |
| Webhook | `trigger.headers`, `trigger.query`, `trigger.body`, `trigger.method`. |
| Schedule | `trigger.scheduled_at`: the scheduled time. |
| File upload | `trigger.bucket`, `trigger.event` (`storage.object.created` or `.updated`), `trigger.record.name`, `.owner`, `.size`, `.mimetype`. Never the content. |

## Reading a file uploaded to Storage

A user uploads a file to a bucket of the project; a flow reads it. The “File upload” trigger starts the flow for each object written to the chosen bucket, and the “Read a source” (`source-read`) and “GDAL” (`gdal`) steps read the object through their `object` parameter.

```json
"steps": [
  { "id": "s1", "name": "envoi", "type": "trigger",
    "trigger": { "kind": "storage", "bucket": "depots", "prefix": "releves/" } },
  { "id": "s2", "name": "lire", "type": "connector", "connector": "source-read@1.3.3",
    "params": { "object": "depots/{{ trigger.record.name }}", "format": "csv" } }
]
```

- The bucket is written as is in the flow: it’s the authorization you give the step. A computed bucket (`{{ … }}/a.csv`) or an internal poad bucket is refused.
- The path can be computed (`{{ trigger.record.name }}`, `{{ input.path }}`). It is checked at run time: no `..`, no `.`, no empty segment, no control character.
- The step reads this object, and only this one, while it runs, with its own token. The flows service reads it on its behalf, streamed, with no size limit.
- The log `poad logs flows bucket=depots` shows the bucket, the path and the size read, never the content or a signed address.

> **Watch out for loops**
> A flow that writes to the bucket it watches restarts itself. Watch a prefix (`releves/`) and write elsewhere. Beyond 120 starts per minute (configurable), uploads are discarded and noted in the log.

A “Function” step can also return a file, read by the following steps like a container’s file (`input: "<étape>/<nom>"`):

```typescript
import { flowStep } from '@poadio/functions';

export default {
  async fetch(request, env) {
    await flowStep(request, env)?.putFile('resultat.csv', 'code;valeur\n1;2,5\n');
    return Response.json({ ok: true });
  },
};
```

## Receiving a webhook

Each flow has its own address and its own token. The token is generated in the editor and shown only once: copy it at that moment. Only its fingerprint is kept.

```bash
curl -X POST 'http://localhost:8000/flows/v1/hooks/traiter-dossier' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"dossier": 12}'
```

The response immediately gives the run’s identifier, without waiting for it to finish.

> **The rate is limited**
> A webhook accepts 120 calls per minute, and starting from an application 60 per user (20 per address for a flow open to everyone). Beyond that, the call is refused with the code `rate_limited` and the delay to wait. Each trigger can set its own rate in its settings.

## Starting from an application

The flow says who is allowed to start it, through its “Application” trigger: any signed-in user, certain roles, or everyone. Without this trigger, the call is refused.

```typescript
const { data, error } = await poad.flows.run('traiter-dossier', { dossier: 12 });
if (error) console.log(error.code);            // not_allowed, invalid_input…

const { data: etat } = await poad.flows.wait(data.run_id);
etat.status;                                   // completed, failed, cancelled
```

A user can only read back the state of their own runs, never their inputs or outputs. In that status, a secret value is replaced by `•••`. A call whose token comes from another branch gets `401 { error: { code: "token_other_branch" } }` (see [Sessions and branches](https://docs.poad.io/0.93/en/authentification/)).

> **For a finer rule, go through a function**
> A function of the project checks whatever it wants (the owner of a row, a quota), then starts the flow with `poadAdmin(env).flows.run(nom, entrée, { caller: caller(request) })`.

## Passing files from one step to the next

Each container step runs alone, in a fresh container. To pass on a file, it writes it to its output folder. When the container ends, the files are kept safe, and the steps placed after it find them in their input folder, stored under the name of the step that produced them.

| Folder | Role | Variable |
| --- | --- | --- |
| `/files/out/` | What the step leaves for the next ones | `POAD_FILES_OUT` |
| `/files/in/<étape>/` | What the previous steps left, read-only | `POAD_FILES_IN` |

```bash
# “telecharger” step
curl -sS -o "$POAD_FILES_OUT/video.mp4" "$URL"

# A step placed after it
ffprobe "$POAD_FILES_IN/telecharger/video.mp4"
```

- A step’s files can be viewed and downloaded in the Flows screen, on the step of a run.
- A step that fails passes nothing on.
- Names are simple: letters, digits, `.`, `_` and `-`, with no subfolder.

> **Files of a reasonable size**
> A file is 50 MB at most with the default storage settings, and a step passes on 50 at most. For a large volume, have the step write directly to a bucket of the project and pass on its path.

## Acting in a service: the “Connection” step

Each service has its component in the palette, like n8n nodes: Todoist, Notion, Airtable, Google Sheets, OpenAI… grouped under Applications and AI, and HTTP under Internet. The Todoist component only offers Todoist connections and Todoist actions; “New Todoist connection” creates one on the spot. A form asks for the action’s parameters; each field accepts an expression: `{{ trigger.record.titre }}`, `{{ steps.page.url }}`.

> **The account of the user who triggers**
> For a personal service (Todoist, Google Sheets, Notion), the connection acts by default with the account of the user who triggers: the application’s user, the one who wrote the row (“Database write” trigger), or the owner of the uploaded file. Each user plugs in their account from the application, with `poad.connections.connect()`. A schedule or a webhook has no user: in that case choose a connection set to “Project account”.

| Service | Actions |
| --- | --- |
| Todoist | Create a task, complete a task, list the tasks of a filter. |
| Notion | Create a page in a database, update a page, query a database. |
| Airtable | Create, update, list records. |
| NocoDB | Create, list rows. |
| Google Sheets | Append a row, read a range. |
| OpenAI, Anthropic, Mistral, Gemini | Generate text, with the type’s default model. |
| Calendly | List appointments. |
| Any HTTP connection | Free-form call: method, path, parameters and JSON body. |

The step’s output is an object (the useful fields and `data`, the whole response) or, for a list, `items` with `count`, `pages` and `truncated`: all pages are read, 10 at most. “Test the action” runs it once, for real, with the values written in the form.

> **Clear errors**
> A connection whose service refuses authentication asks to be reauthorized (External services screen). An overloaded service (429) is called again after a bounded wait. A per-user connection acts on behalf of the user of the “Application” trigger; without that user, the step is refused.

In the logs, `poad logs flows action=create_task` or `connection=mon-todoist` shows each call: connection, type, action, HTTP status, duration and size. Never a parameter, a body or a secret.

## Passwords and keys

A step that calls an external service names a connection from the External services screen: `"connection": "mon-airtable"` for the “HTTP request” step. The address becomes a path (`/v0/…`); the engine’s outbound gateway adds the secret and only sends it to the hosts declared by the connection’s type. The value appears neither in the flow file, nor in an expression, nor in the logs.

A connector that expects a typed credential (a database password, an SFTP server) keeps its `credential:` key, which is still accepted: it names a connection of that type.

What isn’t secret and changes from one environment to another goes in variables: `{{ vars.API_URL }}`. The key of a service without a connector in the catalog goes in a Secret variable, read the same way (`{{ vars.MA_CLE }}`), never shown.

A flow token is a secret variable like any other. Its value never shows up in the run history: it is replaced by `•••`, as in `poad logs`. Writing a secret in clear in a step is refused; **Store** creates the variable and puts `{{ vars.NAME }}` in its place. A flow started right after a variable is created finds it.

## Repeating steps: “For each”

The “For each” step (Logic palette, type `loop`) goes through a list: the output of a previous step or an expression. The steps connected to its “each” output run once per item; they read the item with `{{ item }}` and its rank with `{{ index }}` (from 0). The flow goes on from its “done” output once every item is handled.

```json
"steps": [
  { "id": "s1", "name": "depart", "type": "trigger", "trigger": { "kind": "manual" } },
  { "id": "s2", "name": "tickets", "type": "connector", "connector": "postgres@1.0.1",
    "params": { "sql": "select id, sujet from tickets where relance_due" } },
  { "id": "s3", "name": "pour_chaque", "type": "loop",
    "params": { "items": "{{ steps.tickets.rows }}", "concurrency": 2, "onItemError": "continue" } },
  { "id": "s4", "name": "relancer", "type": "function", "function": "relancer",
    "params": { "id": "{{ item.id }}", "rang": "{{ index }}" } },
  { "id": "s5", "name": "bilan", "type": "set",
    "params": { "values": { "traites": "{{ = len(steps.pour_chaque) }}" } } }
],
"edges": [
  { "from": "s1", "to": "s2" },
  { "from": "s2", "to": "s3" },
  { "from": "s3", "port": "each", "to": "s4" },
  { "from": "s3", "port": "done", "to": "s5" }
]
```

| Setting | Effect |
| --- | --- |
| List (`items`) | An expression that returns a list, such as `{{ steps.tickets.rows }}`, or a written list. |
| In parallel (`concurrency`) | Items handled at the same time: 1 by default, 10 at most. |
| Per batch (`batchSize`) | Above 1, `{{ item }}` is a list of that many items: 100 at most. |
| If an item fails (`onItemError`) | `stop` (default): the loop fails at the first failed item. `continue`: the item gets `{ "error": { "step", "message", "code" } }` in the results, and the loop goes on. |
| Maximum duration (`timeoutSeconds`) | One hour by default: past it, no new turn starts and the loop fails. |

The output of the loop is the list of results, in item order: the output of the last step of the turn, or `{ "<name>": output }` when several steps end the turn. In the history, a step of the body keeps the list of its outputs, item by item.

> **The limits of a loop**
> 1,000 items at most (filter or page before). In the body: logic, functions, callables, e-mails, connection actions and the PostgreSQL step on the project database; no other container step, no loop inside a loop, no write to the Storage. Only the “each” output leads into the body, and the body leads nowhere else. An engine restarted during a loop starts it again from the first item: prefer steps that can safely be replayed.

In the logs, each turn has its line with `flow`, `run_id`, `step` and `index` (the rank of the item, also named `iteration`): `poad logs flows flow=relances step=pour_chaque`, and a single turn with `index=2` (engine 0.93.124, CLI 2.81.77). A failed item adds `body_step`, the body step that failed. Never the value of the items nor a secret.

## Following a run

The Flows screen keeps the history. When you choose a run, the graph is colored step by step, and each step shows what it received, what it returned and the output of its container.

“Cancel” stops the run right away: the current step is marked as failed, its container is stopped, and the following steps don’t start.

```bash
poad flow run traiter-dossier input=entree.json
poad logs flows flow=traiter-dossier since=15m
```

| Step setting | Effect |
| --- | --- |
| Retries | Number of attempts after a failure, and delay between two. |
| Timeout | Beyond it, the step fails. |
| On failure | Stop the flow, or continue anyway. |

> **A source that never stops**
> A GTFS-RT feed every 30 s or a WebSocket does not go through a flow: it is a [real-time stream](https://docs.poad.io/0.93/en/flux-temps-reel/), which stays connected and writes into a table on every message.

## Testing a draft

In the editor, “Test” runs the draft as shown, without saving it: no file written, no version created. The history marks the run “draft”, and the version the draft started from stays in its tooltip. The test output shows at the top of the step’s settings. “Save” remains the only action that creates a version. Through the API: `POST /flows/v1/flows/<name>/run` with `{ "definition": … }`; through the MCP: `flow_start` with `definition`.

The keys of an object written in the flow (the values of a “Set”, for example) keep the order in which you typed them: the editor and the MCP read the file `poad/flows/<name>.json` as it is written.

## The AI assistant in the editor

In full screen, the console bar goes away: the editor has its own **Assistant** button, at the end of its bar, after “Save”. `⌘ J` (Mac) or `Ctrl+J` opens and closes it. The panel opens on the right and pushes the graph: nothing is hidden.

The **Flow · <name>** chip tells what it is about: it receives the open flow (steps, links, reported problems, selected step, shown run) and reads the rest of the project through MCP, read-only (flows, runs, connectors, logs).

- It changes nothing on its own: an addition or a fix comes as a **proposal**, with “Apply”, “Show on the graph” and “Dismiss”.
- “Apply” puts the change in the **draft**, like a change made by hand: “Undo” (or ⌘ Z) removes it, “Test” tries it, “Save” creates the version.
- Starting suggestions: add a step, explain a run error, check the flow.

Each opening and closing of the panel writes a line to the log sink, with the screen, the flow and how (button, shortcut), never the text you typed:

```bash
poad logs meta grep=assistant since=1h      # assistant ouvert (flows, docked)…
```

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
