# Forms

> Lay out a record in sections, tabs and columns, link tables (dropdowns, tags, related lists) and let every user personalize their layout.

The **Form** component shows one record of its store. Placed on a table, it gets its fields by itself; below is how to lay them out and how it handles linked tables.

## Layout

In the designer, the **Layout** panel (under the form’s fields) arranges the record like ServiceNow’s Form Layout: drag fields by their handle, in the panel or right on the canvas (handle at the top right of each cell of the selected form), or use the up and down arrows, add sections, tabs, separators and help texts, set the width of every field.

| Element | What it does |
| --- | --- |
| Section | a titled frame of 1 to 3 columns; **Collapsible** to close it in one click |
| Tab | groups sections; without tabs, everything is on one page |
| Width | Auto, 3, 4, 6, 8, 12 columns out of 12, or per screen size: `12 md:6` (full width on phones, half from md) |
| Separator | a line, with an optional label |
| Help text | an information box in the section |
| Locked | the field keeps its place: users can neither move nor hide it |

Screen sizes are the page ones (xs, sm, md, lg, xl, 2xl). In JSON, the layout is the form’s `formLayout` property:

```json
"formLayout": {
  "tabs": [{ "id": "general", "title": "General" }, { "id": "lignes", "title": "Lines" }],
  "sections": [
    { "id": "commande", "title": "Order", "tab": "general", "columns": 2, "items": [
      { "field": "numero", "locked": true },
      { "field": "client_id", "span": "full" },
      { "field": "date_commande" }, { "field": "statut" },
      { "kind": "separator", "id": "s1" },
      { "field": "remarque", "span": "12 md:6" } ] },
    { "id": "classement", "title": "Tags", "tab": "general", "collapsible": true, "items": [
      { "kind": "many", "id": "etiquettes", "label": "Tags",
        "options": { "store": "etiquettes", "display": "{{ nom }}" },
        "junction": { "store": "commandeEtiquettes", "self": "commande_id", "other": "etiquette_id" } },
      { "kind": "help", "id": "aide", "text": "Tags are saved with the order." } ] },
    { "id": "lignes-commande", "title": "Lines", "tab": "lignes", "items": [
      { "kind": "related", "id": "liste-lignes", "store": "lignesCommande", "title": "Order lines" } ] } ] }
```

**UI policies** target a form field as `fiche.statut` (form name, dot, column): hidden, read-only or required on a condition, as for a component.

## Linked tables

A column that references another table (foreign key) becomes a dropdown when the form is placed: its reference store is created, search runs on the server (10,000 rows are never loaded at once), the label can combine several columns, and an empty choice is offered when the column accepts `null`. Your access rules (RLS) apply: you only see rows you may read.

```json
{ "field": "client_id", "control": "select",
  "options": { "store": "clients", "display": "{{ nom }} ({{ ville }})" },
  "controlProps": { "filter": true, "clearable": true, "openButton": true, "createButton": true } }
```

- **Open** (`openButton`): the linked record in a dialog, editable.
- **Create** (`createButton`): a new row of the linked table in a dialog; once saved, it is chosen in the dropdown.
- **Cascading**: the reference store’s `where` follows another value of the record, through a formula.

```json
{ "name": "villes", "type": "store", "store": { "table": "villes", "reference": true,
  "where": { "pays_id": "{{ commandes.current.pays_id }}" } } }
```

A link table (many to many) gives a **tags** field (`kind: "many"`): adding or removing a tag writes to the link table **in the same transaction** as the record, including for a new record: the record and its rows go in a single batch, the created key is carried over, and a refusal writes nothing. The link table must have a single-column key (an `id` column and the unique pair): with a composite key, multiple choice is not offered and the designer says why. A table that references the record (one to many) gives a **related list** (`kind: "related"`) with Add and Delete.

> The same dropdown is used wherever the form edits a foreign key, Create dialog included. The page generator and the MCP propose these fields on their own.

## Create and check a record

A **Record** store on a table, with no key and no dependency, is a record to create: the page opens on a new record, its fields fill it in, and **Save** creates the row.

A **Save** with nothing to write (no change, or an empty record) stops the action and says so (`nothing_to_save`, `nothing_filled`): the following actions do not run.

- **Required**, ticked on a bound field, becomes a store rule: everything is checked at once, and each error shows under its field, with its label.
- When you bind a table, `NOT NULL` columns without a default make their fields Required, and the choices of a `CHECK` constraint fill the lists.
- The asterisk follows the same rule for every field, whatever its component: a required foreign key shown as its list (“Matériel”) has it too.
- Labels with nothing declared: a foreign key takes the name of its relation (`materiel_id` → “Matériel”), `created_at` becomes “Created” (“Créé le” in French), a choice value its label (“En panne”). The same rule serves lists, records, related lists and constraint messages.
- A column filled by the database (`now()` or `auth.uid()` default, identity, generated column) is never a field to enter, in a bound template as in a “From a table” page.
- A refusal shows only once.
- An error that names two fields shows under each of them: a refused `CHECK (fin > debut)` shows its message under both fields, like an overlap.
- A date without a time entered for a date-time column (`timestamptz`) is saved at midnight, browser local time, and no longer at midnight UTC (01:00 in Paris). A date with its time keeps it; a `date` column stays a day.
- Binding a template removes its examples (titles, subtitle, series, choices, values, people’s names) and gives the title the page’s name; a button that adds a row to the bound store gets the label “Add”. A title written with `{{ }}` stays as it is. The `front_template_applied` line names the cleared examples (`examples_cleared`, `component.property`) and the example components removed entirely (`examples_removed`), 20 at most each: `poad logs app event=front_template_applied`.
- A bound template shows a foreign key by the label of the linked row (`categorie.nom`), never by its key; it no longer has example text, and never targets `auth.users` nor the author columns (`created_by`, `updated_by`), filled by the database.

## Users in lists

A column that targets a user (foreign key to `auth.users`, like `emprunteur_id`) shows by its name, in lists, related lists, records and drop-down lists. Never a raw uuid. This holds in every component, and also on pages already generated.

- The name comes from the project’s **profiles table**: a table of the public schema whose primary key is itself a foreign key to `auth.users` (`profils.id`).
- Its name column is the first one found in this order: `display_name`, `full_name`, `nom_complet`, `nom`, `name`, `username`, `pseudo`, `prenom`, `first_name`, then the e-mail last (`email`, `mail`, `courriel`), only if it is a column of that table.
- The name is read through the API, hence under the rights (RLS) of the profiles table: a user only sees the names they are allowed to read.
- Without a profiles table, or without a readable name: “User” followed by the first 8 characters of the ID (“User 8b80aa3a”; “Utilisateur 8b80aa3a” in French).
- `auth.users` is never read.
- On save, the store a component edits (form, editable table, related list, multiple choice) gets the reference to the profiles table and the formatting `format: { user: true }`, even for a column filled by the database (default `auth.uid()`). This `format` applies to every binding of the store that gives none.

## Personalize

With the **Personalize** option (`personalize`), every signed-in user rearranges their record in the published application: **Personalize** button, drag or arrows, eye to hide, **Default** to go back to the designer layout. `personalizeRoles` limits the option to roles. Locked fields do not move.

Every user’s layout is kept in a system table under RLS: users read and write only their own, and the server refuses a layout for a form that does not allow it. A personal layout only arranges and hides: it adds no field and bypasses no policy.

## Through the MCP

The `front_form_layout` tool reads the layout (without `ops`) or applies gestures at once:

```json
front_form_layout { "front": "…", "page": "commande", "form": "fiche", "ops": [
  { "op": "tab_add", "id": "general", "title": "Général" },
  { "op": "section_add", "id": "classement", "title": "Classement", "tab": "general", "collapsible": true },
  { "op": "move_item", "item": "choix-etiquettes", "section": "classement" },
  { "op": "span", "field": "client_id", "span": "full" },
  { "op": "lock", "field": "numero", "locked": true } ] }
```

## Example: Order record

The catalog offers the **Fiche commande** (order record) example: an order with its customer (searchable dropdown, Open and Create), its tags as many-to-many, and the Lines tab with the related list of order lines.

## Logs

- `front_form_layout` (meta): a layout change in the designer or through the MCP.
- `form_layout_saved`, `form_layout_reset`, `form_layout_refused` (data): a user’s personal layout.
- `app_form_related_saved`, `app_relation_created`, `app_related_error` (app): saving with linked tables.
