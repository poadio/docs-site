# Texts and formulas

> One syntax across the whole platform: a value read with {{ path }}, a computation with {{ formula }} (= optional), a whole value as a formula with = … A displayed text (the Text of a component, a label) stays a text: a leading = is written as is, and a computation goes inside {{ }}.

Any text of a component (label, content of a Text, title, message of a confirmation…) can mix words and values of the page. Two forms to remember:

| Write | What shows |
| --- | --- |
| `{{ path }}` | a value read: `{{ user.email }}`, `{{ clients.current.nom }}`, `{{ query.id }}` |
| `{{ formula }}` | a computation, `=` optional: `{{ lignes.current.qte * lignes.current.pu }}`, `{{ upper(clients.current.nom) }}` — anything that is not a plain path is a formula; `{{ = … }}` still works |
| `= formula` | in a **value** field only (colour, number, choice, date, Visible…): the whole property is a formula, its result keeps its type |

```jsonc
"text": "Bonjour {{ user.email }}"
"text": "Total : {{ = lignes.current.qte * lignes.current.pu | currency:'EUR' }}"
"label": "{{ upper(clients.current.nom) }}"
"color": "= if(stock > 0, 'green', 'red')"
"visible": "= contains(user.roles, 'admin')
```

> **A lone = in the middle of a text computes nothing**
> `Total : = qte * pu` shows as is. In a text that mixes words and a computation, always put the computation in `{{ … }}` (`=` is optional there).

## A leading =: by the type of the field, everywhere

| Field | Leading = | A computation |
| --- | --- | --- |
| **Text**: Text and label of a component, message, subject and body of an e-mail (flow or authentication template), parameter of a connection action, text parameter of a connector | stays text: `= Hello` shows `= Hello` | inside braces: `= {{ prix * qte }} €` shows `= 12 €` |
| **Value**: number, colour, choice, date, Visible and other conditions, value of a “Set”, function input, formula of a transformation | a whole formula: `= prix * qte` is `12` (a number) | `{{ prix * qte }}` alone also gives `12` |

The rule is the same in a page, a flow, a transformation and an e-mail: the same formula gives the same result everywhere. A single `{{ … }}` expression alone in a field, text or value, returns its value as is (number, list, object).

> **One syntax, everywhere**
> Application pages and actions, flows (“Set” and the settings of each step), transformations, connections, e-mails, templates, MCP: braces are written and read the same way, with the same editor (the Logic panel), the same functions and the same messages. A formula copied from a page to a flow gives the same result.

## The Logic panel

In the designer, a condition or a formula is not written in a small field: it opens in the **Logic panel**, above the canvas, which stays visible and follows every valid change without waiting for “Apply”. **Cancel** puts the previous value back; opening then closing rewrites nothing. **Esc** closes the panel; with changes not applied yet, it first asks “Discard the changes?”: **Discard** closes without keeping anything, **Continue** gives the panel back as it was.

- **Visible, Disabled, Read-only, Required**: `Always · Never · If…`. “If…” opens the panel; then the inspector shows a summary such as “ƒ If active and size > 1,000” that reopens it.
- **A property as a formula** (color, number, icon…, ƒ button) and **a text with {{ }}** (`</>` button, or its pills) open in the same panel.
- **Steps** and **Formula** are two views of the same formula, lossless: Read, If… then… else with AND / OR conditions, Depending on the value (cases proposed from the real values of the column), Text, Number, Date, List. The “+” between two steps opens “What to do?”.
- **Tested with**: pick a row of the store (and, when the formula reads `user`, a signed-in member or a visitor); every step and every condition shows its value and verdict, the path taken is highlighted, and the canvas follows the chosen row (a button hidden for it fades, a label is recomputed).
- **Formula**: a large editor with completion (type and value of each field), a single verdict — valid with its result, or the error at its line with the proposed fix (“Did you mean “size”?”) — and the values read. “Apply” stays disabled while there is an error.
- A formula that cannot be drawn as steps (a text with a `| upper` filter, for instance) stays in the Formula view, as is, with the reason.
- The same panel sets the condition of an **If** step of the actions and of a **page policy**.

Nothing changes in what is stored: a condition stays `true`, `false` or a formula `= …`, a text stays a text with its `{{ }}`. For the user, a formula reads `user.id`, `user.email`, `user.role` (`authenticated` for a signed-in member) and `user.roles` (the application roles, e.g. `contains(user.roles, 'admin')`); “Tested with” then offers “Member · admin”, “Member” and “Visitor”.

## Filters

After the value, a filter formats it in the application’s language: `date`, `datetime`, `number`, `currency`, `percent`, `bool`, `upper`, `lower`, `slice`. For example `{{ commande.current.cree_le | date:'long' }}` or `{{ = ht * 1.2 | currency:'EUR' }}`.

## The formula

It is the same grammar as the computed fields of stores and the flows: `+ - * / %`, `= != < <= > >=`, `and`, `or`, `not`, `condition ? then : else`, and functions (`round`, `concat`, `upper`, `today`, `days`…). Never JavaScript: `==`, `&&` or a method call are refused. Grammar and list of functions: [ui.poad.io › Stores › Formula](https://ui.poad.io/en/data/formula/#formule).

```text
Total : = qte * pu                                       # shown as is
Total : {{ lignes.current.qte * lignes.current.pu }}    # computed
```

Formatting and patterns: `format_number(x, decimals?)` and `format_date(d, 'pattern'?)` write in the application language (“1,234.50”, “12/01/2026” in English; pattern: `YYYY MM DD HH mm ss`, `MMMM` the month name, `dddd` the weekday, `[text]` as is). `matches(text, 'regex')` tests a regular expression written between apostrophes, bounded so that it never blocks the page: no back reference (`\1`), no lookaround (`(?=…)`), no nested quantifier (`(a+)+`), 200 characters at most; otherwise `formula_regex`. `\d`, `\w` and `\s` only take ASCII. `if(condition, then, else)` also exists: it is `condition ? then : else`.

```json
"text": "Payé le {{ = format_date(facture.current.paye_le, 'dddd D MMMM YYYY') }}"
"text": "{{ = format_number(total, 2) }} €"
"disabled": "= not matches(saisie.current.cp, '^[0-9]{5}$')"
```

An invalid formula is shown in red on the field, in the designer as in a flow, with its code (for example `formula_unexpected_end`) and, when possible, the fix: `{{ a && b }}` → “write: {{ a and b }}” (**Fix** button). When an action runs, the error goes to the log sink: `poad logs front event=app_action_error`.

## In transformations

Compute step: a computed column is written with the poad formula (`= round(price * qty, 2)`), with the same functions and messages as in applications and flows, in the Logic panel. Paths are the columns of the input step, and the sample row of the preview gives the live values. poad compiles it to SQL (same result as in the browser) and keeps the formula in the file, on a `-- poad:formula = …` line above the generated SQL. Change the formula, not that SQL: SQL edited by hand under the comment is kept as is, in SQL mode. Free SQL remains possible (Written in: SQL).

Filter step: a condition can be a formula (`= price * qty > 100 and status != 'cancelled'`); the row is kept when it is true (empty, 0 and '' are false).

Sources, transform a column: the Formula step (`{ formula: "= upper(v)" }`) reads `v`, the incoming value (`= coalesce(v, 0)`, `= round(v * 1.2, 2)`). It is the same formula as everywhere, computed by Postgres on every load. The SQL expression step (`{v}`) remains for free SQL.
