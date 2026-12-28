# Tests

> Test the database, functions and flows of the project, locally as on poad.io, without leaving anything behind.

Tests live in `poad/tests`, next to the rest of the project, and run the same way everywhere: `poad test`, the Tests screen of the console, the MCP `test_run` tool, CI. Four kinds, freely mixed.

| File | Kind | What it tests |
| --- | --- | --- |
| `*.steps.json` | steps | rights and data, step by step, without code |
| `*.sql` | sql | the database: RLS, constraints, SQL functions (pgTAP), in a rolled-back transaction |
| `*.test.ts` | function | a function, in its real engine, with `@poadio/test` |
| `*.flow.test.ts` | flow | the graph of a flow, run dry |

## Step tests

In the console, Tests › New test › **Steps**: the test is built like a flow, from top to bottom. Prepare (a user), do (add, change or delete a row, call a SQL function), then check (accepted or refused, visible rows, a value). The “Table rights” start writes a first test on its own: Alice adds a row, Bob and a visitor do not see it.

- A value is reused from an earlier step in one click: the id of the added row, the user’s id, a date.
- When it runs, each step says whether it passed; the one that fails shows what was expected and what was received.
- The rows and users of the test are removed at the end.
- The Code tab shows the translation. “Turn into code” makes the test a `.test.ts`; it no longer opens as steps afterwards.

```json
{
  "version": 1,
  "title": "Un objet déjà prêté est refusé",
  "steps": [
    {
      "id": "u_alice",
      "do": "user",
      "name": "alice"
    },
    {
      "id": "perceuse",
      "do": "insert",
      "as": "admin",
      "table": "objets",
      "values": {
        "nom": "Perceuse",
        "statut": "prêté"
      }
    },
    {
      "id": "pret",
      "do": "insert",
      "as": "alice",
      "table": "prets",
      "values": {
        "objet_id": "{{ steps.perceuse.id }}"
      }
    },
    {
      "id": "refus",
      "do": "outcome",
      "step": "pret",
      "expect": "refused",
      "message": "déjà prêté"
    }
  ]
}
```

> A step test that writes never runs in production: run it locally or on another environment.

## SQL tests

Each file runs in a transaction rolled back at the end: nothing is written. Poad helpers create users and switch roles: `create_user`, `act_as`, `act_as_anon`, `act_as_service`, `table_has_rls`, `function_not_exposed`…

```sql
-- poad/tests/rls/notes.sql
select create_user('alice');
select create_user('bob');
insert into public.notes (owner, body) values (user_id('alice'), 'note d''Alice');
select act_as('bob');
select is_empty('select * from public.notes', 'Bob ne voit pas la note d''Alice');
```

## Function tests

The function really runs, with its middleware, variables and connections. Every outbound call must be simulated with `mock()`: otherwise it is refused and the case fails. Only the project API is reached for real.

```typescript
// poad/tests/functions/fiche.test.ts
import { test, invoke, mock, expect, sql, db } from '@poadio/test';

test('la fiche vient de la base et de la météo simulée', async () => {
  const [a] = await sql`insert into public.auteur (nom) values (${'Alice'}) returning id`;
  await db.insert('public.livre', [{ titre: 'Un', auteur: a.id }]);
  mock('https://api.meteo.example/v1/*', { json: { temp: 12 } });
  const res = await invoke('fiche', { as: 'alice', query: { id: a.id } });
  expect(res).toHaveStatus(200);
});
```

- `sql`…`` prepares data as `service_role`: each `${…}` becomes a bound parameter, never pasted text.
- `db.insert`, `db.select`, `db.update`, `db.delete` (always with a filter) and `db.rpc` do the same without SQL.
- An unknown option of `invoke`, `runFlow`, `mock` or `createUser` throws « unknown option » instead of being ignored.

> **Nothing stays in the database**
> Everything a function or flow test file writes is undone at its end: rows written through the API, by `sql` and `db`, test users, and the rows your triggers created for them. A row that existed before and that the test modified is neither deleted nor restored: it is counted. What cannot be undone is listed in the notes of the result, table by table. Storage files too: a `storage.objects` row written by the test, or a file uploaded by a test user, is deleted and its content removed. A file uploaded during the test with the service key is not deleted: it is reported in the notes (`RESTÉ en base : storage.objects`).

Function test users have their own address (`alice@fn.test.poad.invalid`), distinct from the one of SQL tests.

### A function as a flow step

`invoke(fn, { flow })` calls the function as a flow step: `flowStep()` is not null, and `files` serves the files of previous steps, as `step/name`. Files given or written during a case are removed at the end of that case, even with a fixed `run`: the next case does not see them. To share files between cases, put them in `beforeAll`.

```typescript
const res = await invoke('normaliser', {
  flow: { step: 'normaliser', files: { 'telecharger/source.csv': 'a;b\n1;2' } },
});
expect(flowFiles()['normaliser/resume.json']).toBeDefined();
```

## Flow tests

`runFlow(name, { input, mocks })` runs the real graph of the flow, with the engine code, dry: nothing is saved, nothing goes out. The result gives the path taken, the input and output of each step, and the branches followed (`if`, `onError`, `when: failed`). On failure, `r.error` names the step that stopped the flow; failures passed thanks to `onError: "continue"` are listed apart in `r.continued_errors` (`{ step, code, message }`), as in a real run (`continued_errors` of the run, MCP tool `flow_get_run`).

```typescript
// poad/tests/flows/import-communes.flow.test.ts
import { test, runFlow, ok, fail, expect } from '@poadio/test';

test('le téléchargement échoue : on prévient', async () => {
  const r = await runFlow('import-communes', {
    input: { n: 42 },
    mocks: { telecharger: fail('HTTP 503', { code: 'http_error' }), prevenir: { sent: true } },
  });
  expect(r.status).toBe('failed');
  expect(r.path).toEqual(['recu', 'gros', 'telecharger', 'prevenir']);
  expect(r.step('prevenir').input).toMatchObject({ subject: 'Échec : telecharger' });
});
```

| Step | Dry run |
| --- | --- |
| `if`, `switch`, `set`, `merge` | the engine code, as is |
| `function` | runs in the test sandbox unless simulated; its writes are undone |
| `connector`, `action`, `email` | must be simulated, otherwise the step fails (`not_mocked`): nothing goes out during a test |

A simulation: an output, `ok(output, { files })`, `fail('message', { code })`, or a function returning one of them.

### Who starts the flow, which row triggers it

A flow started by an application reads `{{ trigger.caller.id }}`, a flow on a table reads `{{ trigger.record.id }}`. In a dry run, this context is simulated, with the exact shape the engine gives it: `as` (who starts the flow: a `createUser()` user, `{ id, email, role, roles, claims }` or `'anon'`), `record` and `old_record` (the row of a database trigger, the object of a storage trigger), `event`, and `context` for any other key (headers of a webhook…).

```typescript
// Started by an application: who starts the flow
const agent = await createUser('agent');
const r = await runFlow('evenement-export', { as: agent, input: { evenement_id: 12 }, mocks: { … } });
expect(r.step('controler').input).toMatchObject({ user: agent.id });

// Started by a table row: the row
const d = await runFlow('televersement-decoder', { record: { id: 42 }, mocks: { decoder: { gis: false } } });
expect(d.simulated).toEqual({ user: false, record: true });
```

When you give nothing, you get a simulated signed-in user and an empty row: a simulated step never fails for lack of context (a missing reference is `null` there, and `step(name).unresolved` names it). As for real, a client trigger refuses a caller its `allow` does not cover (`caller_refused`). The result says what was simulated (`simulated: { user, record }`), and so do the logs (`test_flow_run`: `simulated_user`, `simulated_record`), never the user nor the row.

## Running tests

```bash
poad test                       # tout
poad test rls/*                 # un dossier, un motif
poad test --kind flow           # sql | function | flow | surface
poad test new flows/import-communes --kind flow
poad test --env recette --junit tests.xml
```

In the console, the Tests screen filters by kind (SQL, Functions, Flows, Surface) and « New test » creates a commented file of each kind.

### Slow cases

A case (or a file) above the `slow_ms` threshold (setting `[tests] slow_ms`, 1,000 ms by default) is reported in `slow`, never failing the test. Only the time of the tested code and its queries counts (`own_ms`): creating test users, starting the sandbox and undoing the writes are excluded and detailed in `excluded`. A slow case gets the advice on RLS policies; a slow file without a slow case only says where the time goes (longest cases, or `beforeAll` / `afterAll`), without blaming RLS.

### With an assistant

- `test_run` runs tests; `background: true` returns an id at once, then `test_run { id }` reads progress and result (useful from `run_code`).
- `test_file { skeleton: "function" | "flow" | "sql" }` gives the commented template of a new file.
- The resource `poad://types/poadio-test.d.ts` gives the types of `@poadio/test`.

## Logs

Each run, file, failed case, data preparation (`test_sql`), cleanup (`test_writes_undone`) and dry flow run (`test_flow_run`) has its line, never with a value: `poad logs test=functions/fiche.test.ts`. See [Logs](https://docs.poad.io/0.94/en/journaux/).
