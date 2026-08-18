# DAX semantics an explainer must get right

Every rule here is a place where a plausible-sounding explanation is *wrong*.
Treat each as a mandatory check before writing prose.

Format: the mechanism, then **Don't say / Say** corrections you can lift almost
verbatim into an explanation.

---

## 1. Row context vs filter context

- **Filter context** = the set of active filters (visuals, slicers, `CALCULATE`,
  RLS). It restricts *which rows are visible*.
- **Row context** = a cursor on a single row, created by iterators (`SUMX`,
  `FILTER`, `ADDCOLUMNS`, …) and by calculated columns. It filters **nothing**.

Consequence: inside `SUMX(Sales, …)`, the aggregate `SUM(Sales[Qty])` still sees
the *whole* filter context, not the current row. Only bare column references like
`Sales[Qty]` read the current row.

> **Don't say:** "For each row it sums that row's amount." (unless the expression
> really reads row-level columns)
> **Say:** "For each row it evaluates `SUM(Sales[Qty])`, which — with no
> `CALCULATE` — still returns the total for the whole visual, not this row."

> **Don't say:** "`FILTER` filters the table." (about a row context)
> **Say:** "`FILTER` walks the table row by row and returns the rows that match;
> it only becomes a filter when passed to `CALCULATE` or used as a table source."

---

## 2. Context transition — the single biggest misexplanation risk

> "Context transition transforms any existing row context into an equivalent
> filter context, which is then used by CALCULATE to evaluate its first
> argument." — SQLBI

- **All columns** of the iterated table enter the filter context, filtered to the
  current row's values.
- **Two prerequisites**: (a) a row context exists, (b) `CALCULATE` /
  `CALCULATETABLE` is present. Both, or nothing happens.
- **Implicit `CALCULATE`**: every *measure reference* is wrapped in an invisible
  `CALCULATE`. So `SUMX(Customer, [Sales Amount])` performs a context transition
  per customer; `SUMX(Customer, SUM(Sales[Amount]))` does **not**, and returns
  total × rowcount.
- Corollary: **a measure reference is not its definition.** Inlining the
  measure's expression in place of the reference changes the result.
- In a **calculated column**, `[Sales Amount]` triggers a transition over all
  columns of the table — the mechanism behind hidden circular dependencies (§11).
- Cost: transition over a wide table is more expensive than over a one-column
  table.

> **Don't say:** "`SUMX(Customer, [Sales Amount])` sums the Sales Amount measure
> for each customer" — true but useless; it hides *why* it works.
> **Say:** "L11 iterates once per customer. Because `[Sales Amount]` is a measure
> reference, DAX wraps it in an invisible `CALCULATE`, which turns 'the current
> customer row' into a filter — so each iteration returns that one customer's
> sales. Replace `[Sales Amount]` with its expression `SUM(Sales[Amount])` and
> every iteration would instead return the grand total."

> **Don't say:** "`RELATEDTABLE` looks up the related rows."
> **Say:** "`RELATEDTABLE` is `CALCULATETABLE` in disguise, so it performs a
> context transition: the current row becomes a filter, and you get that row's
> related rows."

---

## 3. `CALCULATE` filter arguments REPLACE — they don't intersect

> "The semantic of the filter removes any existing filter applied to the same
> column, replacing it with the new filter defined in the predicate condition."
> — SQLBI

- `CALCULATE([Sales], Product[Color] = "Red")` on a row showing Blue returns
  **Red** sales, not blank.
- `KEEPFILTERS(Product[Color] = "Red")` **intersects** instead: Red ∧ current
  selection → blank on the Blue row.
- Filters on *other* columns are always kept/intersected; only the **same column**
  is overwritten.
- `KEEPFILTERS` also replaces the older verbose `FILTER(VALUES(…))` workaround and
  is slightly faster (fewer storage-engine queries).
- **Filter arguments are evaluated in the filter context *outside* `CALCULATE`.**
  They don't see each other and don't see the new context. Worth stating whenever
  a filter argument contains a measure or `MAX(…)`.

> **Don't say:** "This narrows the results to Red."
> **Say:** "This **overrides** whatever colour the visual selected and always
> returns Red — so on a Blue row it still shows Red sales. If the author had
> meant 'Red within the user's selection', they'd have needed `KEEPFILTERS`."

> **Don't say:** "`CALCULATE([M], Date[Date] = MAX(Date[Date]))` is circular."
> **Say:** "The `MAX` is evaluated in the *outer* filter context, before the new
> date filter is applied — so it means 'the last date currently visible', and
> then the filter narrows to exactly that date."

---

## 4. The `ALL` family — filter *removers*, not table returners

| Function | Semantics |
|---|---|
| `ALL(Table)` / `ALL(Col)` | Removes all filters from the table/columns. As a `CALCULATE` argument it is a **filter modifier**, not a table result. |
| `REMOVEFILTERS` | Modern, explicit synonym when used as a modifier. Prefer this wording in explanations. |
| `ALLNOBLANKROW` | Like `ALL` but excludes the blank row added by invalid relationships. |
| `ALLEXCEPT(Table, cols…)` | Removes filters from the **expanded** table except the listed columns — so it also clears filters on related dimensions reachable many-to-one. Common surprise. |
| `ALLSELECTED` | Removes the *last* filter generated by context transition. |

### `ALLSELECTED` in detail — handle with care

- It **does not detect the user's selection.** It removes the last filter
  generated from context transition.
- Context transition pushes **two** filters (the shadow filter context): an
  *outer* filter with the whole iterated table and an *inner* filter with the
  current row. `ALLSELECTED` strips the inner one, exposing the outer.
- Under nested iteration (`SUMX(T, [MeasureUsingAllSelected])`) it removes an
  *intermediate* filter, not the report's original context — "numbers seem to
  make no sense at all".

Rule: whenever `ALLSELECTED` appears, state the **intent** ("denominator = the
user's slicer selection, ignoring the current row's grouping"), then flag that it
only behaves that way in simple placement, and warn explicitly if the measure is
itself iterated or referenced inside another iterator.

> **Don't say:** "`ALLSELECTED` returns the values the user selected."
> **Say:** "`ALLSELECTED(Product[Category])` drops this row's own category filter
> while leaving the slicer selection in place — which is what makes the
> percentages add to 100% *within what the user selected*. Mechanically it
> removes the last filter created by context transition, not 'the user's
> selection', so if this measure is ever wrapped in `SUMX(…)` the denominator
> becomes an intermediate context and the numbers stop making sense."

> **Don't say:** "`ALLEXCEPT(Sales, Sales[Date])` keeps the date filter and
> removes the rest of Sales' filters."
> **Say:** "…and also removes filters on every dimension related to Sales, because
> `ALLEXCEPT` works on the *expanded* table. That's usually more than the author
> intended — check whether a Product or Customer slicer is meant to still apply."

---

## 5. Filter propagation and relationship modifiers

- Filters flow from the **one** side to the **many** side by default, one
  direction only. They do **not** flow many→one unless the relationship is
  bidirectional or `CROSSFILTER` says so.
- `CROSSFILTER(col1, col2, None|OneWay|Both|OneWay_RightFiltersLeft|OneWay_LeftFiltersRight)`
  — only valid inside `CALCULATE`/`CALCULATETABLE`; errors if the columns aren't
  in a relationship; affects **active** relationships only; **cannot** override
  propagation where RLS applies.
- `USERELATIONSHIP(col1, col2)` temporarily activates an *inactive* relationship
  (deactivating the conflicting active one). It **filters nothing by itself**:
  "USERELATIONSHIP does not filter the model, it only changes the active
  relationship." The inactive relationship must already exist, or the measure
  errors.
- `USERELATIONSHIP` in a **calculated column** is broken by design: "the context
  transition happens before the application of CALCULATE modifiers", so the
  transition still filters through the old active relationship. Use `LOOKUPVALUE`
  instead.
- Bidirectional relationships / `CROSSFILTER(…, Both)` are an ambiguity and RLS
  risk — flag them.

> **Don't say:** "`USERELATIONSHIP` filters by ship date."
> **Say:** "`USERELATIONSHIP` swaps which date relationship is live; it adds no
> filter of its own. The visual's existing date filter is what flows through the
> swapped relationship — so the same number is now measured by ship date instead
> of order date."

---

## 6. Expanded tables

- An **expanded table** = the base table plus all columns of tables reachable
  through cascading many-to-one / one-to-one relationships.
- `RELATED(Date[Month])` doesn't "look up" anything — it reads a column that is
  *already part of* Sales' expanded table. Hence `RELATED` works only from the
  many side, and only in a row context.
- `RELATEDTABLE` = `CALCULATETABLE` of the other table ⇒ performs a context
  transition.
- Filtering `Product[Product]` filters "all the tables that contain that column –
  either native or related", which is why a dimension filter reaches the fact
  table with no explicit relationship reference in the DAX.
- Expansion is resolved at **table-definition time** with the relationships
  active at that moment — so a variable defined under `USERELATIONSHIP` carries
  that expansion.
- This is also the mechanism behind `ALLEXCEPT`'s over-clearing.

---

## 7. Iterator semantics

- `SUMX/AVERAGEX/MINX/MAXX/COUNTX/PRODUCTX(table, expr)` — create a row context
  over `table`, evaluate `expr` per row, aggregate. **Filter context unchanged.**
- `FILTER(table, predicate)` — row context over `table`, returns a table; not a
  filter by itself.
- `ADDCOLUMNS(table, name, expr)` — row context over `table`. Preserves the
  **lineage** of the source columns, so filters applied later still propagate.
  Commonly paired with a later `SUMX`/`FILTER`.
- Nested row contexts over the *same* table need `EARLIER` or variables to reach
  the outer row. The presence of `EARLIER` is a strong signal of a
  self-comparison: running total, ranking, or prior-row logic.
- ⚠️ Unverified in the source research (well-known SQLBI guidance, not
  re-confirmed): computing extension columns with `ADDCOLUMNS` over `SUMMARIZE`
  rather than inside `SUMMARIZE` avoids odd filter-context behaviour. Mention it
  only as a hedged note, never as a fact.

**Always name the granularity of iteration** — "once per customer", "once per
date". The granularity *is* the business rule, especially for currency
conversion and semi-additive measures.

---

## 8. Variables

> A variable is computed **once, in the filter context where it is defined**, and
> never recomputed — "it does not matter that the second reference to SalesAmount
> is inside a CALCULATE that removes the filter from Product." — SQLBI

- Evaluation is **lazy** (never used ⇒ never evaluated) but **not** re-evaluated
  per use site.
- A variable holding a table keeps its expanded-table lineage from definition
  time.

> **Don't say:** "Inside this `CALCULATE`, `_sales` is recalculated without the
> product filter."
> **Say:** "`_sales` was already computed on L3, under the visual's filters. The
> `CALCULATE` on L7 cannot change it — variables are evaluated once, where they
> are defined. If the author expected the `ALL` to affect `_sales`, that's a bug."

Rule: **every `VAR` gets its capture context named** — "captured under the
visual's filters, before the `ALL` below removes them".

---

## 9. BLANK semantics

BLANK is not SQL NULL. It coerces to `0` / `""` in most operations.

| Expression | Result |
|---|---|
| `BLANK() + 4` | `4` |
| `BLANK() * 4` | `BLANK` (multiplication propagates) |
| `BLANK() / 4` | `BLANK` |
| `4 / BLANK()` | Infinity |
| `BLANK() = 0` | TRUE |
| `BLANK() == 0` | FALSE (strict equality) |
| `COUNTROWS(FILTER(t, FALSE))` | `BLANK`, **not 0** — empty table converts to BLANK |

- `IF` with a Boolean result type coerces BLANK to FALSE; `IF` with no else
  branch returns BLANK.
- `SWITCH` uses ISBLANK-like logic internally, so a BLANK comparison should be
  listed **first** or BLANK may match a FALSE/0 branch.
- `DIVIDE(n, d [, alt])` returns `alt` (default BLANK) when `d` is 0 **or** blank;
  `/` returns Infinity or an error. `DIVIDE` runs in the formula engine — faster
  than an `IF` guard, slower than native `/`. The alternate result must be a
  constant.
- Detect blanks with `ISBLANK`, never `= 0`.

**Business consequence to surface every time:** a blank measure makes the row
**disappear from the visual entirely**; `0` keeps it visible. This is usually
*why* the original author chose `DIVIDE`, or a blank-returning `IF`.

---

## 10. Time intelligence

- Every time-intelligence function contains a hidden `CALCULATE`/`CALCULATETABLE`
  and works on a **table of dates**. `DATESYTD(Date[Date])` is a table function
  used as a `CALCULATE` filter argument; `TOTALYTD` is the wrapper that already
  includes the `CALCULATE`.
- Requirements: a dedicated date table, contiguous dates covering all fact dates,
  related to the fact table, on a real **Date** data-type column, **marked as a
  date table**.
- Mark as Date Table mechanism (SQLBI): "the DAX engine automatically adds an ALL
  function over the same table in each CALCULATE statement where a filter over the
  column used in that setting" — i.e. it clears filters on the date table's
  *other* columns (Year, Month, …). Without it, a Year/Month filter stays active
  alongside the generated date filter and silently truncates the result. The same
  automatic `ALL` occurs when filtering a Date-type column that is the primary key
  of a relationship. Workaround if unmarked: add an explicit `ALL(Calendar)`
  inside the `CALCULATE`, or relate on a Date column.

Function meanings for explanations:

| Function | Say |
|---|---|
| `DATESYTD(Date[Date] [, "MM/DD"])` | Dates from the start of the (fiscal) year to the last date in context. |
| `SAMEPERIODLASTYEAR(dates)` | = `DATEADD(dates, -1, YEAR)`. Shifts the current selection back one year, preserving its shape. |
| `DATEADD(dates, n, interval)` | Shifts, with "same relative day" logic; can behave oddly on incomplete months/quarters. |
| `PARALLELPERIOD(dates, n, interval)` | Returns the **full** shifted period regardless of how partial the current selection is. State this whenever it appears — comparing a partial month to a full month is a frequent bug. |
| `DATESBETWEEN` / `DATESINPERIOD(dates, start, n, interval)` | Explicit windows; `DATESINPERIOD` is the standard moving-average building block. |
| `LASTDATE` / `FIRSTDATE` | Return **one-row tables**, not scalars. `MAX`/`MIN` are the scalar equivalents and usually what was meant in a comparison. |
| `CLOSINGBALANCE*` / `OPENINGBALANCE*` | Semi-additive wrappers. |

Also flag: time intelligence applied to a **fact-table** date column instead of
the date table's key; and a filter left on the date table's Year column while the
measure shifts dates. For auto date/time (`Table[Col].[Level]`), see
`hidden-influences.md`.

---

## 11. Calculated columns vs measures; circular dependency

- **Calculated column**: evaluated at refresh, row by row, in a row context, with
  **no** filter context (the whole model). Stored in the model.
- **Measure**: evaluated at query time in the current filter context, with no row
  context.
- ⇒ The same expression means different things in the two places. If you are
  explaining a `column` block rather than a `measure` block, **say so in the first
  line** of the explanation.
- Circular dependency: using `CALCULATE` — or any measure reference, which implies
  `CALCULATE` — in a calculated column makes that column depend on **all** columns
  of the table via context transition; two such columns become mutually dependent.
- `VALUES`/`ALL` create a dependency on the **blank row** of a relationship, which
  breaks when calculated columns/tables participate in relationships. Documented
  fixes: `ALLEXCEPT(Table, Table[Key])` to narrow the dependency; `DISTINCT`
  instead of `VALUES`; `ALLNOBLANKROW` instead of `ALL`; expand `SELECTEDVALUE`
  into its `IF(HASONEVALUE(…), VALUES(…))` form.

---

## 12. Ranking precision

`RANKX(table, expression, [value], [order], [ties: SKIP|DENSE])`. Always state
which tie mode is in effect (`SKIP` is the default). On a Decimal measure,
floating-point ties give unexpected ranks — dax.guide recommends the newer `RANK`
function, a Currency data type, or explicit rounding. `RANKX` in a row context
performs a context transition on the measure it evaluates.

---

## 13. Performance smells (mention, don't fix)

Worth one line in the explanation because it tells the reader *why* the measure
is slow, but the fix belongs to `power-bi-dax-optimization`:

`FILTER` over a fact table (materializes); nested iterators (`SUMX(SUMX(…))`);
`SUMX` over `Sales` calling a measure (context transition per row over a wide
table); many `CALCULATE`s over wide tables; `DISTINCTCOUNT` with bidirectional
filters; iterating `VALUES` of a high-cardinality column; `TREATAS` over a
computed value (formula-engine work).
