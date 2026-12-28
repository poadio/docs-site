# Errors

> What your users see when a request fails: a clear sentence in their language, and a handler at each level of the application.

*An error bubbles up to the first level that handles it; otherwise, the default behaviour.*

- Component — the button, the table…
- Containers — panel, tabs
- Page — Error
- Application — last handler
- Default — notification, sign-in, error page

## What the client receives

Every `/rest/v1` error has the same shape, in the requested language (`Accept-Language`, French by default). The `message` is a sentence to show as is: never a constraint name, SQL or a typed value.

```json
{
  "error": {
    "kind": "duplicate",
    "message": "The value of “E-mail” is already in use.",
    "code": "23505",
    "request_id": "80e99a64-…",
    "resource": "clients",
    "operation": "insert",
    "fields": [
      "email"
    ],
    "existing": {
      "id": 1
    }
  }
}
```

| kind | Status | When |
| --- | --- | --- |
| forbidden | 403 | an RLS policy refuses the write |
| forbidden_or_missing | 403 | update or delete a row by its key, nothing touched (missing or forbidden) |
| duplicate | 409 | unique value already taken (`fields`, `existing`) |
| linked | 409 | deleting a referenced row (`linked.resource`, `linked.count`) |
| overlap | 409 | overlap with an existing row (exclusion constraint); `fields` gives its columns, and the error shows under those fields |
| required | 422 | required field empty (`column`) |
| invalid | 422 | value refused by a CHECK or malformed |
| session | 401 | session expired or missing |
| too_large | 413 | body too large, or map over 2 MB (`geo_too_large`, with a translated `hint`: send the zoom, filter) |
| timeout | 500 | too long (504 before engine 0.93.153: test `kind`, not the status) |
| unavailable | 503 | database unavailable |

A bulk write that touches no row is still a success; the `x-poad-rows` header says how many rows were touched. The technical detail goes to the logs with the same `request_id`: `poad logs data error_kind=duplicate`.

## Your own messages

In a migration, give an RLS policy or a constraint the message your users will see:

```sql
select poad.set_message('policy', 'tickets_insert_support',
  'Seuls les membres de l''équipe support peuvent créer un ticket.',
  'Only support team members can create a ticket.');
```

The name may be prefixed by the table (`tickets.tickets_insert_support`). An unknown name fails the migration; an empty message removes it. The assistant does it too (MCP tool `db_set_error_message`).

Without writing a migration: **Database › Tables › Constraints** gives, for each constraint (unique, link, check, exclusion…), the message the user sees when it refuses a write. Without a message, the API says a default sentence:

- unique: the value is already used;
- link: the value does not exist;
- check: the condition in plain words, for example “« Retour » doit être supérieur ou égal à « Emprunt »” (“Return” must be greater than or equal to “Loan”);
- exclusion: the period overlaps another one.

- In a sentence, a column takes its label: the declared label, otherwise the relation’s name for a foreign key (`materiel_id` → “Matériel”, never “Materiel id”), “Créé le” for `created_at` (“Created” in English), otherwise its name made readable (`debut` → “Début”): the same rule as the forms and lists of applications.
- The response carries `labels`, the label written for each column cited (`{ "materiel_id": "Matériel" }`). `@poadio/data` passes it on: in an application, the label of the bound form field replaces it (“From”, “To”).
- A `NOT NULL` constraint has its **Required** tag in the Constraints screen; without a message, the sentence is “… is required.”.

```sql
select poad.set_message('constraint', 'prets.retour_apres_emprunt',
  'Le retour ne peut pas précéder l''emprunt.',
  'The return cannot come before the loan.');
```

Run in the SQL editor, `poad.set_message` also shows in **To save** and becomes a migration (object type `constraint` or `policy`). On the assistant side, `db_describe_table` returns each constraint’s message.

## In an application

Each component, each page and the application have the **Error** event. The first level with actions handles the error; the **Let it bubble up** action passes it to the level above. **The application one is the global handler** (engine 0.93.150): every front error reaches it when nobody handled it before — rendering of a component, exception in a click, an input or a Code step, refused store read or write (rights, 404, network), action (flow, function, navigation), unhandled promise, JavaScript error. The variables `error.kind` (`forbidden`, `not_found`, `network`, `render`, `code`…), `error.message` (the sentence for the end user), `error.code`, `error.request_id`, `error.component`, `error.store`, `error.existing`, `error.linked`… are available in actions, code and the Logic panel.

> With nothing set: a discreet notification with the sentence and the request number; the faulty component shows its error frame and the rest of the page keeps working; a refused session opens the sign-in screen over the page, with no other notification, and you stay on it. A visitor who never signed in reads “Sign in to continue.”, not “Your session has expired” (`app_reauth_requested` carries `had_session`). The system error page only appears when the whole page cannot be shown. Every error goes to the log sink (`app_render_error`, `app_component_error`, `app_store_error`, `app_error_handled`…), even when handled, never with an entered value.

### Form without a record

A form bound to a table with no current record (empty table, no row visible to the user) is a **creation** form: the first input opens a new record, **Save** inserts it. The “No record to show” text only appears on a read-only form.

## data-js

```ts
const poad = createClient(url, anonKey, { locale: 'fr' });
const { error } = await poad.from('clients').create({ nom, email });
if (error?.kind === 'duplicate') toast(error.message, error.existing);
```
