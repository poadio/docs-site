# Applications

> Design an application in the console: the Designer, component settings, stores, events, Preview and publishing.

An application is designed in the console, with no server of yours: pages, components bound to your tables by stores, code or actions on events. poad serves it at its own address; it signs in with the project’s users and follows their RLS rights. For your first one, follow [My first application](https://docs.poad.io/0.93/en/ma-premiere-application/).

## Where to find it

**Clients › Applications** lists the project’s applications; **New application** creates one (a name is enough, the address never changes afterwards). Each application has its sub-menu:

| Screen | What it shows |
| --- | --- |
| Home | What your visitors see (live, version, address) and your draft (unpublished changes); visits over 7 days, signed-in users, display errors, display time; the list of pages and their state (New, Live, Offline). |
| Pages | Every page, as a **Canvas** or a **Table**; **New page**, **Go to a page** (⌘K), the **Addresses** and the access (**Private**). |
| Menu | The application’s menu, shared by its pages. |
| Appearance | Theme, colors, sign-in screen. |

## The Designer

The designer draws a page. On the left, **Components** (the palette, sorted by category: Layout, Forms, Editors, Data, Map, Schedule, Navigation, View, Integration, Non-visual) and **Layers** (the page’s tree). A click on a component adds it, a drag places it. In the middle, the page; on the right, the **Properties** panel of the chosen component.

At the top: **Desktop**, **Tablet**, **Phone** for the width; **View as** to see the page with another user’s rights; **History** to go back to a version; **Policies** for the page’s rules; **Assistant** to have AI build it; **Preview** and **Publish**.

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

For a table: **What the store reads** (**List**, **Record**, **Detail**), the **Columns** read, a **Filter**, a **Sort**, **Load when shown**, **Realtime**. The store only reads the ticked columns and those a component uses.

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
- **One field, one entry**: a rule added to a field already bound completes its entry. Two fields that read the same column are flagged with a warning (`field_same_column`).
- **Declare a field** opens on the **Column** kind: a default or a rule on a column. **Formula (computed)** is picked from the list; an empty formula (just “=”) is never saved, and the field keeps its binding.
- **Changing the source**: `store_fields_remapped` also gives `lookups: [{ field, key, to }]`; `to` is `null` when the key must be linked by hand.
- A technical value without a label shows readable: `en_cours` becomes “En cours”.

### Task board and calendar

The columns of the **Task board** are the choices of the Status field, with their value, label, colour and order. They show even when empty. poad fills them from the column’s `CHECK` constraint, and **From the database** reads them again.

- A card whose value is in no column goes into **Others**, which only appears when needed.
- The **Due date** role shows the deadline on the card.
- **Calendar**: the top bar (‹ Today ›) changes the period; it shows by default. Without a date, it opens on the current month.
- Counts have whole-number ticks.
- The **Kanban** and **Calendar** templates (version 2) no longer have a hard-coded date: the calendar opens on the current month, and the kanban cards show each task’s due date and person.

## Events, code and actions

Each event is filled with **Actions** (steps, no code) or **Code** (TypeScript, run in the browser). The code receives the stores, the components (`ui`), the user and the page:

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Saved');
}
```

The order of events, cancelling an operation, page and application events: [Application events](https://docs.poad.io/0.93/en/evenements-applications/). Errors seen by users: [Errors](https://docs.poad.io/0.93/en/erreurs/). Address parameters: [Address and parameters](https://docs.poad.io/0.93/en/adresse-et-parametres/).

## Preview

**Preview** runs the page for real, with the session’s data and rights (or those of the user chosen in **View as**). The bottom bar offers **Design** (back to the designer) and **Inspector** (the stores’ state, their graph, the trace of events). **Play** opens the application for real, draft included, in a new tab.

## Publish

Everything you do in the designer stays a draft. **Publish** lists the changes (new or changed pages), takes a version note, and makes a numbered version of it: visitors see it on their next load. **Keep private** publishes without opening the application to everyone. Each published version stays in **History**.

An application is **Open** by default: if nobody set its visibility, it opens to everyone at its first publication. Set to **Private** beforehand (in **Visibility**, through `settings.access` from the MCP or the API, or through `access` in `front.json`), it stays private, first publication included: the Publish window already ticks **Keep private**. After that, publishing no longer changes access, unless you ask for it (`access: "public"`). As long as it is neither set nor published, **Visibility** therefore shows it **Open**, like the list, the API (`visibility`) and the MCP. Choosing **Private** is really saved.

## State of an application

An application has a single state, the same in the list, the Home, Publications and the canvas:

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

Display errors, the `console.log` of event code and the stores’ calls arrive in **Project › Logs**, with the name of the application, the page and the function: [Logs](https://docs.poad.io/0.93/en/journaux/).
