# Repeater

> One card for each row of a store: as a list, a card grid or a scrolling row. The card is drawn with components, in HTML, or by fields.

*A card drawn once, repeated for each row of the store.*

- Store — the rows
- Card — drawn once
- item, index — the row of each card
- Cards — list, grid, row

The **repeater** (the `dataview` component) shows one card for each row of its store. You draw **one** card in the designer, with a sample row; the preview shows all the others.

## Three ways to draw the card

| Card | What you do | What for |
| --- | --- | --- |
| Components | Place texts, images, buttons, badges, fields, charts… in the card, as on the page. | The common case: rich cards, in-place editing, buttons per row. |
| HTML | Write an HTML template with `{{ item.x }}` and formulas, in a code editor. | Free layout, XTemplate style. |
| Fields | Pick fields by role: image, label, description. | The former simple card: nothing to draw. |

A former repeater keeps its card by fields. **Draw the card** (designer tabs menu) turns it into components bound to the same fields, which you then move and complete.

## In a card: item and index

| You write | You get |
| --- | --- |
| `{{ item.nom }}` | The nom field of this card’s row |
| `{{ index }}` | The rank of the row in the store, 0 for the first |
| `{{ = if(item.stock > 0, 'In stock', 'Out of stock') }}` | A formula on the row |
| `{{ catalogue.item.nom }}` | The row of the catalogue repeater, one level up (nested repeater) |

These are the same texts and formulas as everywhere else (see [Texts and formulas](https://docs.poad.io/0.93/en/textes-et-formules/)): `item` and `index` are only added inside a card.

## Acting on a card’s row

- A field bound to the repeater’s store (a number, a checkbox, a text) reads and **writes the row of its card**. The store’s **Save** action sends the changes.
- A button of the card gets its row: before its actions, it becomes the current row of the store; its actions read `{{ item.x }}`, `event.row`, `event.index`.
- **Card click** (`rowClick`) gives `event.row`, `event.index`, `event.id`.
- **Selectable**: a click selects the card; it becomes the current row of the store, marked and announced to screen readers.

## Example: Product catalog

A grid of cards: image, name, price, stock badge and an **Add** button, disabled when out of stock. It is also in the designer catalog.

```json
{
  "id": "catalogue", "type": "dataview", "name": "catalogue",
  "x": 0, "y": 0, "w": 24, "h": 14,
  "data": { "store": "produits" },
  "props": { "card": "components", "layout": "grid", "gridMin": "220px", "selectable": true },
  "templates": [{ "id": "fiche", "kind": "*", "grid": { "items": [
    { "id": "c-img", "type": "image", "x": 0, "y": 0, "w": 24, "h": 4, "data": { "store": "produits", "field": "image" } },
    { "id": "c-nom", "type": "heading", "x": 0, "y": 4, "w": 24, "h": 1, "data": { "store": "produits", "field": "nom" } },
    { "id": "c-prix", "type": "text", "x": 0, "y": 5, "w": 12, "h": 1, "props": { "text": "{{ item.prix | currency }}" } },
    { "id": "c-stock", "type": "tag", "x": 12, "y": 5, "w": 12, "h": 1,
      "props": { "value": "= if(item.stock > 0, 'In stock', 'Out of stock')", "severity": "= if(item.stock > 0, 'success', 'danger')" } },
    { "id": "c-ajout", "type": "button", "name": "ajouter", "x": 0, "y": 6, "w": 24, "h": 1,
      "props": { "label": "Add", "disabled": "= item.stock = 0" },
      "events": { "click": [
        { "store": "produits", "method": "setField", "field": "panier", "value": { "op": "inc" } },
        { "ui": "toast", "summary": "{{ item.nom }} added to the cart" }
      ] } }
  ] } }]
}
```

## HTML template

With **Card: HTML**, each card is this template, filled by its row. Values are escaped: a row can never inject a tag. The template is sanitised like the HTML component (no script, no form, no `on…` attribute) and its CSS stays inside the card.

```html
<style>
  .p { display: flex; flex-direction: column; gap: 6px; padding: 12px; border: 1px solid #d0d7de; border-radius: 10px; }
  .ko { color: #b42318; }
</style>
<div class="p">
  <b>{{ item.nom }}</b>
  <span>{{ item.prix | currency }}</span>
  <span class="{{ = if(item.stock > 0, 'ok', 'ko') }}">{{ = if(item.stock > 0, concat('In stock: ', item.stock), 'Out of stock') }}</span>
  <a href="#" data-action="add">Add</a>
</div>
```

A click on a `data-action="…"` element fires **Card click** with `event.action` (here `add`) and `event.element`. Write a button as `<a href="#" data-action="…">`.

## Nested repeater

A repeater placed in a card repeats a list of the row (the **List** property, for example `{{ item.reviews }}`). In its card, `item` is the inner row; the one above is read by the name of its repeater. Three levels at most.

```json
{
  "type": "dataview", "name": "reviewsList",
  "props": { "card": "components", "layout": "list", "source": "{{ item.reviews }}" },
  "templates": [{ "id": "avis", "kind": "*", "grid": { "items": [
    { "type": "text", "props": { "text": "{{ catalogue.item.nom }} : {{ item.note }}/5" } }
  ] } }]
}
```

## Layout, pages and large volumes

| Setting | Effect |
| --- | --- |
| Layout | List, grid (columns per screen width, or minimum card width) or scrolling row |
| Pages or Load more | A paginator, or a button that adds the rest |
| Empty message, skeletons | What you see without rows, and while loading |
| Virtual scrolling | Automatic beyond 200 cards: only visible cards are drawn |

> A card that does not render leaves an `app_repeat_template_error` line in the logs (`poad logs app`), with the repeater and component names; a sanitised HTML template, an `app_repeat_html_sanitized` line. Never the row values.

With the assistant (MCP), `front_place_component` places a component in the card: `into: { panel: { canvas: "catalogue", kind: "*" } }`.
