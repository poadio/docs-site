# Computed columns

> A store formula computed by the database: the column is read, filtered and sorted like any other, without a migration.

`computed` adds to a read columns computed by the database from store formulas (the same language as the computed fields of applications). They are read, filtered and sorted like a real column; nothing is written to the table.

```typescript
const { data } = await poad.from('passages').find({
  computed: {
    retard_min: '= round(retard_s / 60, 1)',
    en_retard: '= retard_min > 5',
  },
  where: { en_retard: true },
  order: [['retard_min', 'desc']],
  limit: 20,
});
// each row carries retard_min and en_retard
```

`count` and `calc` accept them too:

```typescript
const { data: n } = await poad.from('passages').count({
  computed: { semaine: '= days(date, today()) <= 7' },
  where: { semaine: true },
});
```

## What a formula can do

| Family | Functions |
| --- | --- |
| Arithmetic | `+ - * / %`, `round`, `abs`, `min`, `max` |
| Comparison and logic | `= != > >= < <=`, `and`, `or`, `not`, `if`, `coalesce` |
| Text | `concat`, `lower`, `upper`, `trim`, `len`, `matches` (bounded regular expression, written between apostrophes) |
| Dates | `now`, `today`, `year`, `month`, `day`, `days`, `add_days` |
| Formatting | `format_number`, `format_date` (in French on the server) |
| Aggregates (in `calc` only) | `sum`, `avg`, `count`, `count_distinct`, `min`, `max` |

A formula reads the table’s columns and the computed columns declared before it. List and object functions (`list`, `pluck`, `toggle`…) stay in the browser. In a store field, so do `format_number` and `format_date`: they write in the page language, which the database does not know.

> The browser and the database give the same value for the same formula: both play the same set of cases at each release.

## Rules

- A name in lowercase letters, digits and `_`, 64 characters at most, that is not already a column of the table.
- An invalid formula, a function outside the list or an unknown column: `400` refusal, with the faulty path (`computed.retard_min`).
- `today()` and date buckets are in UTC.

To compute totals over these columns, see [Calculate in a binding](https://docs.poad.io/0.93/en/base-de-donnees/calculer-dans-une-liaison/). From an assistant, `db_select_rows`, `db_count_rows` and `db_calc` take the same `computed`.
