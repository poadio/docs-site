# Address and parameters

> A page’s address parameters (/game/:id, ?turn=3): declare them in the inspector, give them a type and a default value, and use them everywhere as variables.

An application page has an **address**: `/clients`, `/game/:id`. What varies in the address is a **parameter**: a **path** parameter (`:id` in `/game/:id`) or a **query** parameter (`?turn=3` at the end of the address). Each parameter is a page variable, usable everywhere without code.

## Declaring parameters

In the designer, open **Page**: under the address, the **Parameters** section lists the path parameters, taken from the address itself, and the query parameters, which you add by name (**?x= parameter**). For each one:

- **Type**: Text, Number or Yes / no. The value read from the address is converted: `?turn=3` gives the number 3, `?archived=yes` the boolean true (true, 1, yes, oui, on, vrai; false, 0, no, non, off, faux). A uuid stays Text.
- **Default**: the value when the parameter is missing or empty. Offered for a query parameter and for an optional path parameter (`:move?`).
- **Help**: one sentence, shown in formula completion.
- The copy button gives the ready-made expression: `{{ route.params.id }}`, `{{ route.query.turn }}`.

The declaration lives in the page, so in its versioned file `poad/fronts/<application>/pages/<page>.json`:

```json
{ "id": "game", "path": "/game/:id",
  "params": [
    { "name": "id", "in": "path", "description": "The game" },
    { "name": "turn", "in": "query", "type": "number", "default": 1 }
  ] }
```

A text path parameter with no default and no help does not need to be written: it exists as soon as it is in the address. When you change the address, the declaration of a path parameter that is no longer there goes with it. Without a declaration, every parameter stays text, as before.

## Using them everywhere

`route.params.x` (path) and `route.query.x` (query) are readable in every text and formula, **If** conditions, UI policies, the Logic panel, store filters (`where`) and key, actions and events of components, stores, the page and the application. `query.x` stays a shortcut for `route.query.x`. Values follow the address: going from `/game/A` to `/game/B` reloads the filtered stores without reloading the page.

In a formula field, **Available data** starts with the **Address** chips (`:id`, `?turn`): one click inserts the variable. Completion offers them first, by name.

```json
{ "name": "moves", "type": "store",
  "store": { "source": "table", "table": "moves",
             "where": { "game_id": "{{ route.params.id }}" } } }
```

> A uuid is handled as text: `{{ route.params.id }}` is enough to filter a uuid column, with no conversion and no `beforeLoad` function. `page.id` is the page identifier in the application (`game`), not an address parameter.

In a page function, `route.params`, `route.query` and `query` are typed from the declaration (`route.query.turn` is a `number`).

## Unreadable value

A value that does not convert (`?turn=abc` for a number) takes the default value, or nothing. The page still shows, and an `app_route_param_invalid` line goes to the logs (`poad logs app`) with the page, the parameter, its place and its type, never the value received.

## Through MCP

An agent declares parameters with `front_save` (page + patch: `{"params": [...]}`); `front_get_catalog` describes them in the routing section, and the expression scope returns them in `address`. A declaration error has its code: `page_param_name`, `page_param_duplicate`, `page_param_type`, `page_param_default`.
