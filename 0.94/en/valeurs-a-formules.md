# Formula values

> A value holding {{ }} reads as chips, is edited in a large editor and checked against its type; a store waits instead of sending an empty value.

Wherever a value can hold `{{ }}` — the value of a condition in a store **Filter**, a function argument, a text, a label —, the designer shows it **whole** and tells you whether it fits before the database refuses it.

## At rest: chips

Outside typing, each `{{ }}` becomes a readable chip; fixed text stays as is. The box wraps instead of cutting the end.

| You write | You see |
| --- | --- |
| `{{ route.params.id }}` | Address :id |
| `{{ route.query.tour }}` | Query ?tour |
| `{{ coups.current.notation }}` | coups · notation |
| `{{ user.email }}` | User · email |
| `{{ upper(nom) }}` | ƒ upper(nom) |

When the expected type is known — the column of a filter, a function argument —, a badge checks it with the preview: **uuid ✓**, or **text, uuid expected** in orange with the reason below.

> Two `{{ }}` side by side, like `{{ route.query.x }}{{ route.params.id }}`, give **text** put end to end: never a uuid or a number. The badge says so: “2 pieces put end to end make text, not a uuid. Keep a single chip, or write a formula.”

## The large formula editor

A click on the chips, or **⌘ E** (**Ctrl E**) in the box, opens the **Logic** panel in **Formula** view, the same everywhere:

- the whole expression, coloured;
- **Insert**: **+ Address :id**, **+ Query ?tour** (the declared parameters of the page), **+ Store field**, **+ User**, **+ Function…** — no syntax to know;
- the **Result** computed with the trial address and the preview data, and the empty piece if any (“Query ?x is empty”);
- **Pieces**: the value as chips and the expected type check;
- **Cancel** / **Apply**.

Typing directly still works: Tab enters the box, `{{` completion works as before.

## The waiting store

When a filter value is empty — `{{ route.params.id }}` with no id in the address, or an empty piece of a composed value —, the store **does not query the database**. The bound table or data view says so with an hourglass: “Waiting for the address :id.” An empty message the page wrote itself comes first.

In the designer, the store **Preview** names the filter and the empty piece (“Filter partie_id: “Query ?x” is empty with the trial address. Nothing is read.”) with **Open the filter**.

## A value of the wrong type

If the database still refuses a value (code 22P02 and neighbours), the message names the column and the expected type: ““partie_id” expects a uuid: the value of the filter is not one.” — instead of “The database refused this value.”. Never the value itself.

## For the assistant (MCP)

`front_inspect_page` returns `filter_value_composed` (store, column, chips), `store_waiting` (the empty expressions; `stores[].waiting`) and `filter_value_type` (column, type).

## Logs

```bash
poad logs app event=app_store_waiting
poad logs app store=coups
```

`app_store_waiting` carries `store` and `waiting` (the labels, `:id`); `app_store_error` for a value of the wrong type carries `column` and `expected_type`. Never a value.
