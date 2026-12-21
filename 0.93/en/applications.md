# Applications

> Design an application in the console: the Designer, component settings, stores, events, Preview and publishing.

An application is designed in the console, with no server of yours: pages, components bound to your tables by stores, code or actions on events. poad serves it at its own address; it signs in with the project’s users and follows their RLS rights. For your first one, follow [My first application](https://docs.poad.io/0.93/en/ma-premiere-application/).

## Where to find it

In the menu, **Applications › Applications** lists the project’s applications; **New application** creates one (a name is enough, the address never changes afterwards). Each application has its sub-menu:

| Screen | What it shows |
| --- | --- |
| Overview | What your visitors see (live, version, address) and your draft (unpublished changes); visits over 7 days, signed-in users, display errors, display time; the list of pages and their state (New, Live, Offline). |
| Pages | Every page, as a **Canvas** or a **Table**; **New page** (empty, template or **From a table**), **Go to a page** (⌘K), the **Addresses** and each page’s **Access**. |
| Menu | The application’s menu, shared by its pages. |
| Appearance | Theme, colors. |
| Sign-in screen | The application’s sign-in screen. |
| Events | All event handlers, page by page. |

## The Designer

The designer draws a page. On the left, **Components** (the palette, sorted by category: Layout, Forms, Editors, Data, Map, Schedule, Navigation, View, Integration, Non-visual) and **Layers** (the page’s tree). A click on a component adds it, a drag places it. In the middle, the page; on the right, the **Properties** panel of the chosen component.

At the top: **Desktop**, **Tablet**, **Phone** for the width; **View as** to see the page with another user’s rights (a role or a specific user of the project); **History** to go back to a version; **Policies** for the page’s rules; **Assistant** to have AI build it; **Preview** and **Publish**.

## A component’s settings

The **Properties** panel has two tabs. **Properties**: every real setting of the component, sorted in sections (Data, Visibility, General, Content, Appearance, Behavior), with a search; a click on a setting shows its help at the bottom of the panel. **Events**: what happens on a click, when a value changes, when the component appears…

- **A fixed value or a formula**: every setting takes `{{ }}` (a value read, a calculation); see [Formula values](https://docs.poad.io/0.93/en/valeurs-a-formules/) and [Texts and formulas](https://docs.poad.io/0.93/en/textes-et-formules/).
- **Visible**: Always, Never or If… (a condition); **Visibility** adds rules per role.
- **Data**: the component’s store, its columns, a calculation (group, total); see [Calculating in a binding](https://docs.poad.io/0.93/en/base-de-donnees/calculer-dans-une-liaison/).
- **Double-click** a component in the page: its main event opens (`button1_click` for a button), as code or as actions.

> **What each component does**
> The components are the same in every framework: their documentation, with examples to try, is on [ui.poad.io](https://ui.poad.io/). Here, what is specific to the designer: stores, events, publishing.

## Stores

A store is a non-visual data source. It is created at the bottom of the designer, **Non-visual components**: on the **Page** row (read by this page) or the **Application** row (read by every page and the layout). Data components bind to it; a component placed when a store exists binds to it by itself.

| Source | What the store reads |
| --- | --- |
| Table | The rows of a table, under RLS. |
| SQL view | A database view. |
| Postgres function | The result of a SQL function, with its parameters. |
| Function | The result of a project [function](https://docs.poad.io/0.93/en/fonctions/). |
| Local | Declared fields, kept in the browser. |
| Presence | Who is here, in [realtime](https://docs.poad.io/0.93/en/temps-reel/). |
| Room | The state of a [room](https://docs.poad.io/0.93/en/salons/). |

For a table: **What the store reads** (**List**, **Record**, **Detail**), the **Columns** read, a **Filter**, a **Sort**, **Load when shown**, **Realtime**. The store only reads the ticked columns and those a component uses. A store never targets `auth.users`: author columns (`created_by`, `updated_by`) are not typed in.

A store on a table can include its relations to a single row: with `include: ["materiel"]`, the fields `materiel.nom`, `materiel.etat`… can be read, read-only, in bindings, filters, formulas and columns. A linked label can be filtered too: `materiel_nom: "Vélo"` keeps the rows whose key leads to “Vélo”.

```json
{ "name": "prets", "type": "store", "store": { "table": "prets",
  "include": ["materiel"],
  "where": { "materiel_nom": "Vélo" } } }
```

- **Search**: `ilike`, `notIlike` and search ignore accents and case: “velo” finds “Vélo”.
- **Search in included relations**: a list’s search (table, filter bar) also looks in the text columns of included relations. “vélo” finds the booking whose `materiel.nom` is “Vélo cargo”. The server searches the linked table, under its permissions (RLS).
- **Filter bar**: filters are set in fields. The written value stays `column=Label|kind|options`, and a column can be `relation.column`.
- **Realtime of a view**: the view follows the tables it reads (`realtimeFrom`, filled in on save, 20 tables at most). A view that reads no table cannot be realtime (`store_realtime_view`).
- **Realtime**: off by default, and changing the source no longer turns it on. Once on, the box announces the migration before saving (“On save: turns on realtime for prets (migration).”); the migration only covers the tables this application newly asks for.
- **One field, one entry**: a rule added to a field already bound completes its entry. Two fields that read the same column are flagged with a warning (`field_same_column`).
- **Declare a field** opens on the **Column** kind: a default or a rule on a column. **Formula (computed)** is picked from the list; an empty formula (just “=”) is never saved, and the field keeps its binding.
- **Changing the source**: `store_fields_remapped` also gives `lookups: [{ field, key, to }]`; `to` is `null` when the key must be linked by hand.
- A technical value without a label is shown readable, accents included: `en_cours` becomes “En cours”, `demandee` “Demandée”.
- **Formatting declared in the store**: a `format` of a store field (decimals, currency, percent, date, thousands separator, `user`) applies to every binding of that store that gives none, the related list of a record as the List, like the header, the reference and the choices.

### Task board and calendar

The columns of the **Task board** are the choices of the Status field, with their value, label, colour and order. They show even when empty. poad fills them from the column’s `CHECK` constraint, and **From the database** reads them again.

- A card whose value is in no column goes into **Others**, which only appears when needed.
- The **Due date** role shows the deadline on the card.
- **Calendar**: the top bar (‹ Today ›) changes the period; it shows by default. Without a date, it opens on the current month.
- Counts have whole-number ticks.
- The **Kanban** and **Calendar** templates (version 2) no longer have a hard-coded date: the calendar opens on the current month, and the kanban cards show each task’s due date and person.

## New page from a table

**New page** › **From a table** starts from the real schema of a table served by the API, with no example to remove. Pick the table, then the kind of page; the name and the address are suggested.

| Kind | What the page does |
| --- | --- |
| **Form** | A record to create; after “Saved”, the form starts empty again. |
| **List** | A table with search, sort and pagination. |
| **Record** | One row read by the ID in the address (`/<table>/:id`), read only. |
| **List and record** | The table on the left; the clicked row becomes the record on the right, editable; **Add**. |

- Each field has a readable label, by the same rule as forms, lists, records, related lists and constraint messages: a foreign key takes the name of its relation (`materiel_id` → “Matériel”), `created_at` becomes “Created” (`updated_at`: “Updated”; “Créé le”, “Modifié le” in French), a choice value shows its label (“En panne”, “Demandée”, never `en_panne`).
- A foreign key becomes a list that shows the label of the linked row; a `CHECK` becomes a list of choices; a `NOT NULL` column without a default becomes Required.
- Columns filled by the database are never to be entered: a `now()` default (or `current_timestamp`…), an `auth.uid()` author, an identity, a generated column. A proposed date (`current_date` default) stays a field you can change. A creation date stays readable in the List and the Record. The same rule applies to a template bound to a table.
- A required foreign key, shown as its list, carries the asterisk like any Required field.
- A table outside the API (`auth.users`, internal tables) is refused (`table_outside_api`).
- A column that targets a user (foreign key to `auth.users`) shows their name, never a raw uuid: see [Forms](https://docs.poad.io/0.93/en/formulaires/), “Users in lists”.
- MCP: `front_save` with `from_table: { table, kind }`, `kind` being `form`, `list`, `record` or `list-record`. Each generated page leaves a `front_page_generated` line (table, kind, fields).

## Events, code and actions

Each event is filled with **Actions** (steps, no code) or **Code** (TypeScript, run in the browser). The code receives the stores, the components (`ui`), the user and the page:

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Saved');
}
```

The order of events, cancelling an operation, page and application events: [Application events](https://docs.poad.io/0.93/en/evenements-applications/). Errors seen by users: [Errors](https://docs.poad.io/0.93/en/erreurs/). Address parameters: [Address and parameters](https://docs.poad.io/0.93/en/adresse-et-parametres/).

## Preview

**Preview** runs the page for real, with the session’s data and rights (or those of the user chosen in **View as**). The bottom bar offers **Design** (back to the designer) and **Inspector** (the stores’ state, their graph, the trace of events). The inspector shows the page’s stores, then the application’s, marked **App** (read once, readable on every page); it stays open on a denied page and on the sign-in screen. **Play** opens the application for real, draft included, in a new tab.

## Access to a page

In the page inspector, **Access** has three choices: **All** (no sign-in), **Members** (signed-in users) or **Condition**. A condition is set in the Logic panel, as boxes or as a formula. It reads the user (`user`), the address (`route`, `query`) and the application’s stores. In a **Private** application, the tooltip of **All** says so: the page opens without sign-in, but only with the preview link, as long as the application is not **Open** (Visibility).

Example: keep a page for managers whose role is stored in a table. Add an application store `profil` on the `profils` table, key `{{ user.id }}`, then the condition `profil.current.role` equal to `gestionnaire`. The store is read once at sign-in; a page store does not work here.

```json
{ "name": "profil", "type": "store",
  "store": { "source": "table", "table": "profils", "key": "{{ user.id }}", "keyColumn": "id" } }

"access": "= profil.current.role = 'gestionnaire'"
```

- A page with a condition first asks for sign-in. Signed in, for whom the condition is false: its menu entry disappears, and its direct address shows “Access denied” instead of the page. An `app_page_denied` line goes to the log sink (the page, the reason, the stores read; the user’s ID, `user_id`, like every line, never their e-mail nor a value read by the condition).
- The menu follows the access of the pages, everywhere: the layout menu, the top bar, the navigation bar. In **Menu**, an entry can also have its own condition: the entry’s eye, **Visible if…**. A restricted page is marked in the list of pages by the **Condition** tag, and in the menu editor by a badge without text (shield icon) whose tooltip says “Page access condition: the entry hides itself for whoever cannot open it.”. A menu row that is too full wraps to the next line; nothing leaves the frame.
- **View as**, at the top of the designer, also offers the project’s users (search by e-mail). The preview then shows their menu, their pages and their data, read only. Only the ID is kept, never a token.
- An unreadable condition is reported on save (`page_access_invalid`, `menu_visible_invalid`) and counts as “false” when shown. It is never published: see “Never published invalid” below.
- **A SQL function in the condition**: `= est_gestionnaire()`, or `= est_gestionnaire() or profil.current.role = 'admin'`. The Logic panel offers, checks and accepts the same functions: the project’s boolean SQL functions that `authenticated` can execute (`GRANT EXECUTE`). In the **Formula** view, completion and the function search offer them (**SQL functions** group), and the formula is accepted as is; an “=” typed at the start out of habit is ignored. In the **Steps** view, the “+” has a **SQL functions** section that places the call with one box per argument. The **Formula** field of a menu entry (**Visible if…**) completes and underlines with the same list.
- Its value comes from the server, never from the browser: it calls the function with the visitor’s session (their role and ID); in the preview, for the user chosen under **View as**. The call is read only, cut after 3 seconds, always rolled back.
- The result is kept for one minute. While the call runs, neither the page nor the entry shows; a failure (excluded function, refusal, timeout) counts as a denial.
- Only the functions written in the application’s conditions (pages and menu, 8 at most per condition) are called, and only if a right could call them (same rules as [Rights without SQL](https://docs.poad.io/0.93/en/base-de-donnees/droits-sans-sql/): executable by `authenticated`, a single version, a single value) and if they return a boolean. Otherwise, saving warns (`page_access_function`, `menu_visible_function`), a `front_access_function` line goes to the log sink under the app service (`poad logs app event=front_access_function`), and the condition counts as “false”.
- Logs: `front_access_call` (meta service), one line per call with the function, the result (`true`, `false` or `error` and its `error_code`) and the duration, never the value of an argument. A page denied by the function leaves `app_page_denied` with `reason=function` (the server said no) or `reason=function_error` (the call failed) and `function=…`: `poad logs app event=app_page_denied reason=function_error`.
- **Visitor without a session**: facing a function `anon` cannot execute, the condition counts as “false” without any call (the page asks for sign-in, the menu entry hides). A single info line `front_access_call` with `reason=not_signed_in` for the request, never a warning on every visit.
- The preview of a draft whose condition calls a function not yet published leaves an info line `front_access_call` (`error_code=not_in_conditions`), not a warning; for a visitor, the same error stays a warning.

> **Hiding a page does not protect the data**
> The API stays open to whoever is allowed to read. The database rights protect the rows: set them in [Rights without SQL](https://docs.poad.io/0.93/en/base-de-donnees/droits-sans-sql/). The page inspector links to the rights of each table it reads.

The subtitle of the sign-in screen says why it opens: “This page is reserved for the project users.” for a restricted page, “Sign in to save.” for a save that needs sign-in on an open page, “Sign in to your account.” when Sign in is chosen. MCP: `front_save` writes `pages[].access` and an entry’s `visible`.

### “SQL function” step

In the **Steps** view of the Logic panel, a SQL function of the project becomes a “SQL function · name()” card. Each argument of the function has its box, and a function without arguments shows “No argument.”. The card gives the value (true or false) for the user chosen in **View as**. This value is computed by the server under that user’s session, read-only. The cross removes the step.

### Never published invalid

A page or menu access condition that cannot be read, or that calls an unusable function (without `GRANT EXECUTE … TO authenticated`), is never saved from the menu editor. If the draft contains one, publishing is refused (`front_field_errors`) with the path of the field to fix.

### Readable users everywhere

Any column linked to `auth.users` shows the user’s name, in every component and on pages already generated (see [Forms](https://docs.poad.io/0.93/en/formulaires/)).

## Publish

Everything you do in the designer stays a draft. **Publish** lists the changes (new or changed pages), takes a version note, and makes a numbered version of it: visitors see it on their next load. **Keep private**, ticked as long as the application is not open, publishes without opening it to everyone. Each published version stays in **History**.

An application is born **Private**: only those who have the preview link see it, even after its first publication. Opening it to everyone is an explicit action: **Visibility** › **Open**, or **Keep private** unticked in the Publish window (`access: "public"` from the MCP or the API, `access` in `front.json`). After that, publishing no longer changes access, unless you ask for it. Applications already published keep their access: nothing gets closed.

## State of an application

An application has a single state, the same in the list, the Overview, Publications and the canvas:

| State | What visitors see |
| --- | --- |
| **Live · version N** | Published and **Open**: anyone can open its address. |
| **Private · version N** | Published but **Private**: only people with the preview link see it. Its published pages are indeed online. |
| **Never published** | Nothing: there is only a draft. No preview link yet: it appears at the first publication. |

The MCP says it the same way: `front_list` returns `state` (`published`, `private` or `never_published`), and `preview_url` only for a published, Private application.

## Delete an application

**Delete**, in the list of applications, asks you to type its name again. Deleting is final: its pages, its draft and its published versions are erased, its `poad/fronts/<name>` folder is removed and its address no longer answers. The project’s tables, users and files do not change. It is the same deletion from the console, the API or the MCP.

On poad.io, a deletion is a commit of the project repository, whether it comes from the console, the API or the MCP: “Application Prêts : supprimée” (the message is in French). The `front_deleted` line goes to the log sink, with the name, the folder and the origin (`via`).

> **In git**
> An application is a folder of the project, versioned by git: [Applications as files](https://docs.poad.io/0.93/en/applications-en-fichiers/).

## In the logs

Display errors, the `console.log` of event code and the stores’ calls arrive in **Delivery › Logs**, with the name of the application, the page and the function: [Logs](https://docs.poad.io/0.93/en/journaux/).
