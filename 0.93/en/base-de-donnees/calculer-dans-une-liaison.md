# Calculate in a binding

> Totals, averages, top N, table footers, pivot and previous period computed by the database, over the whole filtered result, in a single request: the store navigates, the binding calculates.

An application store only loads one page of rows. A total, an average or a ranking, however, covers **the whole** filtered result: the database computes them, under the user’s role (RLS rules apply), and all the calculations of a screen go in a single request.

## In the designer

A component that shows a figure or groups (KPI, text, heading, badge, meter, progress bar, chart, table, usage bar, list, timeline) has a **Calculation** section in its binding, under the store choice. The map, calendar, Gantt, tree or diagram read rows one by one: they have none.

### A KPI

- **Function**: None (the value of the current record), Count, Sum, Average, Median, Min, Max, Distinct values or Formula (`= sum(total) / count()`).
- **Column**: the store columns that fit (numeric for a sum or an average). A column computed in the browser only is greyed out, with the explanation in a tooltip.
- **Condition**: added to the store filter, before the calculation (“delays over 5 min”).
- **Compare**: the previous period on a date column. The store must filter a period on that column; the KPI variation comes from it.

Under the value, the KPI says what it covers: “average over 2,189 rows”. The **Calculation basis** property hides it. While calculating, the value gives way to a skeleton of the same height: nothing moves. A bound KPI never shows the catalogue example values (the 11200 comparison of a new indicator), even in the designer: an example property you have not written stays empty.

### A chart

- **Group by**: a column, one bar per value; a date groups by day, week, month, quarter or year.
- **Value**: **Count** counts the rows of each group, with no value column. Sum, Average… need a numeric column; with none, the section says so: use Count, or a column computed by a Transformation.
- **Several values**: “Add a value” gives one more series (number of passages and average delay per station, for instance).
- **Scope**: **All** of the filtered result, or the **Selection** (the rows ticked in a table bound to the same store, 1,000 at most).
- **Sort**: descending, ascending or by label; **Top**: the first N groups, and the **Others** box adds the exact total of the rest.
- A group without a value is shown “(empty)”.

Without a calculation, a bound chart draws the rows of the store **page**, not everything: the section says so (“Shows the store page (15 rows)”) and the **Calculate…** button sets, in one click, a grouping by the label (or the first text column), which counts, or sums the value if it is numeric. More than 1,000 groups without a top N: the chart shows the first 1,000 and says so, “1,000 groups of 2,190: add a limit (top N)”.

### A table

- **Footer**: for each column, a function (None, Count, Sum, Average, Median, Min, Max, Distinct) and its scope (All or Selection). The footer says what it covers: “Average · over 2,189 rows”, “Sum · 3 selected rows”; a table in batch editing adds “excluding 2 pending changes”.
- **Group by**: the table shows one row per group (read-only, 1,000 groups at most), with one column per value.
- **Pivot**: a second column whose values each become a table column (per month for a date): stations as rows, months as columns. No top N.

In a store inspector, **Linked calculations** lists, read-only, the calculations of the components that read it, footer included (`passagesTable.footer.retard_min`); a click leads to the component.

Under the section, a status line follows the preview: “Average of delay_min · over 2,189 rows · 12 ms · server”. On error, it gives the message and the step that fixes it (add a period filter to the store, compute in a Transformation…).

> Changing page, sorting or selecting rows in a table runs no calculation. Changing the store filter runs one, for every component calculating on that store; in realtime, the changes of one second are grouped.

### The result in an expression

A component that calculates exposes its result under its name, wherever an expression is allowed (text, heading, visibility, event condition):

- `{{ retardMoyen.value }}`: the value of a single-measure calculation;
- `{{ retardMoyen.basis.rows }}`: the number of rows it covers, `{{ retardMoyen.previous.value }}` the previous period;
- `{{ garesEnRetard.rows }}`: the groups of a grouped calculation; `{{ k.values.<as> }}` each measure of a multi-measure calculation;
- `{{ retardMoyen.status }}` (`computing`, `ready`, `error`) and `{{ retardMoyen.error }}`. A store of the same name wins.

Example: a text “Average {{ retardMoyen.value }} min over {{ retardMoyen.basis.rows }} trains” follows the KPI, filters included, with no extra calculation. The expression editor’s completion offers these names. The **Calculations** tab of the page inspector (preview) lists each component that calculates: its value or groups, its basis, its duration, server or browser, the cache and the error.

An exact Postgres number (`numeric`: average, median, sum of a `numeric` column) comes as text from the API, so nothing is lost. In an application the result becomes a JavaScript number: `{{ retardMoyen.value }}` reads `4.71` in English inside a text (2 decimals at most, more with `| number:'0.000'`) and can be compared and computed with. A JavaScript number keeps 15 to 17 significant digits; beyond that it is rounded. Only measure values are converted: a group column (a code such as "01") stays text.

## In an application definition

The calculation is written in the component binding, `data.calc`. It is what the designer writes, what the assistant reads (MCP `front_get_catalog`, section `calc`) and what saving checks (codes `calc_*`).

```json
{
  "type": "kpi",
  "name": "retardMoyen",
  "props": { "label": "Average delay", "suffix": " min", "decimals": 1 },
  "data": {
    "store": "passages",
    "calc": { "fn": "avg", "field": "retard_min", "compare": { "on": "date", "shift": "period" } }
  }
}
```

```json
{
  "type": "chart",
  "name": "garesEnRetard",
  "props": { "chartType": "bar" },
  "data": {
    "store": "passages",
    "calc": {
      "group": ["gare"],
      "fn": "count",
      "where": { "retard_min": { "gt": 5 } },
      "order": "desc", "limit": 10, "others": true
    }
  }
}
```

```json
{
  "type": "table",
  "name": "passagesTable",
  "data": {
    "store": "passages",
    "footer": {
      "retard_min": { "fn": "avg" },
      "gare": { "fn": "count" },
      "retard_s": { "fn": "sum", "scope": "selection" }
    }
  }
}
```

```json
{
  "type": "table",
  "name": "parGareEtMois",
  "data": {
    "store": "passages",
    "calc": {
      "group": ["gare", { "field": "date", "by": "month", "as": "mois" }],
      "fn": "count",
      "pivot": { "field": "mois" }
    }
  }
}
```

The first group holds the label, the second the series, the measures the value: a chart with a calculation has no roles to choose. The old forms no longer exist: the store Totals mode (`summary`, `aggregate`), the “View” source (`derived`), the binding shortcut `{ field, fn }` and the table `showSummary` property. A total always goes in the binding of the component that shows it.

### In code

```typescript
// in the code of a page
const r = await stores.passages.calc({ fn: 'avg', field: 'retard_min' });
r.value        // 4.2
r.basis.rows   // 2189 : rows the calculation covers
r.where        // 'server' (table, vue) or 'client' (local store)
```

```html
<script setup lang="ts">
import { useCalc } from '@poadio/data/vue';
const moyen = useCalc({ store: 'passages', calc: { fn: 'avg', field: 'retard_min' } });
</script>
<template>
  <p>{{ moyen.value }} min · {{ moyen.basis.rows }}</p>
</template>
```

The React (`useCalc`), Angular (`injectCalc`) and framework-free (`createCalcController`) adapters give the same state: `status`, `value` or `rows`, `basis`, `previous`, `where`, `ms`.

## With @poadio/data

```typescript
const { data, error } = await poad.from('passages').calc({
  where: { date: { gte: '2026-12-01', lt: '2026-12-15' } },
  computed: { retard_min: '= round(retard_s / 60, 1)' },
  calcs: {
    moyen: { fn: 'avg', field: 'retard_min', compare: { on: 'date' } },
    enRetard: { fn: 'count', where: { retard_s: { gt: 300 } } },
    top: {
      group: ['gare'],
      measures: [{ fn: 'avg', field: 'retard_min', as: 'retard' }],
      order: 'desc', limit: 15, others: true,
    },
    parMois: { group: [{ field: 'date', by: 'month', as: 'mois' }], fn: 'count' },
  },
});
```

The response gives each calculation by its name, with the number of rows it covers:

```json
{
  "results": {
    "moyen": { "value": 0.9, "rows": 2189, "previous": 1.1, "previous_rows": 2050 },
    "enRetard": { "value": 212, "rows": 212 },
    "top": {
      "rows": [{ "gare": "Lyon Part-Dieu", "retard": 2.4, "rows": 310 }, …],
      "others": { "retard": 0.7, "rows": 1204 },
      "groups": 412,
      "truncated": false
    },
    "parMois": { "rows": [{ "mois": "2026-12-01", "count": 2189, "rows": 2189 }], "groups": 1, "truncated": false }
  },
  "ms": 38,
  "cache": "miss"
}
```

## A calculation

| Key | Role |
| --- | --- |
| `fn`, `field` | Short form: `count` (without `field`: the number of rows), `sum`, `avg`, `median`, `min`, `max`, `distinct` (distinct values). |
| `measures` | Several measures: `[{ fn, field, as }]` (16 at most). |
| `formula` | An aggregate formula: `= sum(amount) / count()`. |
| `where` | A condition added to the request’s, for this calculation only. |
| `group` | Up to 4 columns; a date groups by `day`, `week`, `month`, `quarter` or `year` (in UTC): `{ field: 'date', by: 'month', as: 'month' }`. |
| `having` | Filter on the measures: `{ total: { gt: 1000 } }`. |
| `order` | `'desc'` or `'asc'` (first measure), or `[['month', 'asc']]`. |
| `limit`, `others` | Top N (1 to 1,000) and an “Others” row computed exactly over the rest, empty groups included. |
| `pivot` | `{ field: 'mois', values? }`: table only. The server returns flat groups (`values` narrows them), the table pivots: one column per value (`Nord`, `Ile_de_France`, `v2026`), `<column>_<measure>` with several measures. Never with `limit` or `others` (`calc_invalid`). |
| `compare` | `{ on: 'date', shift: 'period' }`: the same value over the previous period. The column must be bounded in the `where` (`gte` and `lt`, or `between`); `shift` also takes `day`, `week`, `month` or `year`. |
| `scope`, `keys` | `'selection'`: only the rows of `keys` (1,000 at most), for instance those ticked in a grid. |

The request also takes `search: { term, columns }` (free search) and `computed` ([computed columns](https://docs.poad.io/0.93/en/base-de-donnees/colonnes-calculees/), usable everywhere in the calculations).

## Limits and errors

- 32 calculations per request, 1,000 groups per calculation: beyond that, without `limit`, the first 1,000 and `truncated: true`.
- 5 seconds at most: beyond that, each calculation comes back as a `calc_timeout` error.
- An invalid calculation comes back alone as an error, `{ error: { code, message, path } }` (`calc_unknown_column`, `calc_compare_no_range`, `calc_selection_too_large`…); the others are computed.
- The same request, under the same rights, is served from a 2-second cache (`cache: 'hit'`), emptied as soon as a row of the table changes.
- `footer` (column footer) goes on a table only: elsewhere, `calc_not_supported`. A table with a calculation must group (`calc_invalid` otherwise).

> Only the columns of the table (or view) and your computed columns are accepted, never SQL: the service compiles the request, which goes through the same rules as `find`.

## Through the API

```bash
curl -X POST "$URL/rest/v1/passages/calc" \
  -H "apikey: your-public-key" -H "Authorization: Bearer $JETON" \
  -H "Content-Type: application/json" \
  -d '{ "where": { "gare": "Lyon Part-Dieu" }, "calcs": { "n": { "fn": "count" } } }'
```

`POST /rest/v1/<table>/calc`; for a function returning rows (`setof`): `POST /rest/v1/rpc/<function>/calc` with `args`, or `poad.rpcCalc('function', { args, calcs })`.

## From an assistant (MCP)

The `db_calc` tool takes the same request, plus `table` (or `rpc`), under the MCP token’s role:

```json
{ "table": "passages",
  "where": { "date": { "gte": "2026-12-01", "lt": "2026-12-15" } },
  "calcs": { "top": { "group": ["gare"], "fn": "count", "order": "desc", "limit": 10, "others": true } } }
```

## In the logs

Each calculation writes a line: `poad logs data event=calc` shows the table, the number of calculations, the functions, the groups, the time and the cache; `event=calc_timeout` and `event=calc_refused` the timeouts and refusals. For one component: `poad logs calc=retardMoyen` gathers its lines, those of the data service and those of the application (`app_calc_*`). Never the filtered values nor the results. See [Logs](https://docs.poad.io/0.93/en/journaux/).
