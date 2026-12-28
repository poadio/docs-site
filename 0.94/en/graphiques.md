# Charts

> The 20 types of the Chart component, which type for which question, server-side calculation, format, export and the click that filters.

The designer’s **Chart** component draws 20 types. Pick the type from the **question** asked of the data; the designer and the assistant suggest the same one.

## Which type for which question

| Question | Type | Data |
| --- | --- | --- |
| Compare categories | Bars (horizontal for long labels) | label + value, or a grouped calculation |
| Change over time | Line, Area | calculation grouped by day, week, month |
| Parts of a whole | Pie, Doughnut (≤ 6 parts), Treemap | calculation with top N and “Others” |
| Changing composition | Stacked area or bars, 100% | two groups (date, category) |
| Two quantities with different units | Mixed, second axis | two measures |
| Relation between two measures | Scatter, Bubbles | x, y (and size) roles |
| Steps that lose people | Funnel | grouped calculation, descending order |
| What makes a difference | Waterfall | items and changes; the total is added |
| Intensity across two categories | Heatmap | two groups (columns, rows) |
| Daily activity over the year | Calendar | calculation grouped by day |
| Hierarchy | Treemap, Sunburst | two groups (cell, parent block) |
| Flows from an origin to a destination | Sankey | source, target, value roles |
| One value against a target | Gauge, Progress | a calculation without group, min and max |
| Spread of a measure | Box plot | label + value, values one by one |

## Bind to a table

Bind the chart to a store, then give it a **calculation**: the database groups over the **whole** filtered result, in one query, under your rights. The store navigates, the binding calculates: no total is computed in the store. Without a calculation, the chart shows the current page of the store, like a table.

```
{
  "type": "chart",
  "props": {
    "chartType": "treemap",
    "format": "currency"
  },
  "data": {
    "store": "ventes",
    "calc": {
      "group": [
        "produit",
        "categorie"
      ],
      "fn": "sum",
      "field": "montant"
    }
  }
}
```

A scatter, bubbles or a box plot read the rows one by one (x, y, size roles; or label and value); a sankey reads source, target and value.

## Look

- **Stacking**: none, stacked or 100%. **Horizontal**, **Curve** smooth, straight or step, **Second axis** for a mixed chart.
- **Format**: number, currency, percent or compact; ISO dates in labels read by themselves (day, month, year).
- **Legend**, light or dark theme colours, data table for screen readers, PNG, SVG and CSV **Export**.
- **Advanced options**: a JSON object of Chart.js options, merged last.

## Filter another component on click

The chart’s **Click** event gives `event.label`, `event.value` and `event.series` (sankey: `event.source`, `event.target`; calendar: `event.date`). A “Filter” action on another store with `{{ event.label }}` is enough.

> No Plotly nor ECharts: bars, lines and waterfalls go through Chart.js (loaded only when the page has one); funnel, heatmap, calendar, treemap, sunburst, sankey, gauge, progress and box plot are drawn in SVG by poad, with no dependency.
