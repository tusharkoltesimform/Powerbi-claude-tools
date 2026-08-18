# Worked examples: the quality bar

Four fully worked explanations. Read these before your first explanation in a
session — they set the exact tone, layering, and level of detail to imitate.
Each follows the [output template](../SKILL.md#output-template): business
summary → what it returns → assumptions → numbered listing → walkthrough →
gotchas → worked numeric example.

---

## Example 1 — YoY % with `USERELATIONSHIP`

```dax
 1 | Sales YoY % (Ship Date) :=
 2 | VAR CurrentSales =
 3 |     CALCULATE (
 4 |         [Sales Amount],
 5 |         USERELATIONSHIP ( Sales[ShipDateKey], 'Date'[DateKey] )
 6 |     )
 7 | VAR PriorSales =
 8 |     CALCULATE (
 9 |         [Sales Amount],
10 |         USERELATIONSHIP ( Sales[ShipDateKey], 'Date'[DateKey] ),
11 |         SAMEPERIODLASTYEAR ( 'Date'[Date] )
12 |     )
13 | VAR Result =
14 |     IF (
15 |         NOT ISBLANK ( CurrentSales ),
16 |         DIVIDE ( CurrentSales - PriorSales, PriorSales )
17 |     )
18 | RETURN
19 |     Result
```

**In one line.** Growth in shipped sales versus the same period one year
earlier, as a percentage.

**What it returns.** A percentage (ratio). Blank when there were no shipped
sales in the current period, or when there were none a year ago.

**Assumes.** A date table marked as a date table with a contiguous
`Date[Date]`; an **inactive** relationship
`Sales[ShipDateKey] → Date[DateKey]` existing in the model (the active
relationship is presumably by order date); a `[Sales Amount]` measure whose
definition wasn't inspected here.

**Walkthrough.**
1. **L2–L6 — `CurrentSales`.** Sales Amount for the period the visual is
   showing, but measured by **ship** date rather than order date.
   `USERELATIONSHIP` swaps which date relationship is live; it adds no filter
   of its own — the visual's existing date filter is what flows through the
   swapped relationship.
2. **L7–L12 — `PriorSales`.** The same shipped-sales figure, with the
   visual's date selection replaced by the equivalent dates 12 months
   earlier. `SAMEPERIODLASTYEAR` returns that shifted set of dates, and
   because it's a `CALCULATE` filter argument on `Date[Date]`, it
   **overrides** the visual's date filter rather than narrowing it. The
   `USERELATIONSHIP` is repeated because modifiers don't carry over from the
   first variable.
3. **L13–L17 — `Result`.** If the current period has no shipped sales at
   all, return blank so the row disappears from the visual rather than
   showing a misleading −100%. Otherwise divide the change by the
   prior-year base; `DIVIDE` returns blank (not an error) when the prior
   year is zero or blank, e.g. for products launched this year.
4. **L18–L19.** Returns the ratio; the measure's `formatString` is what
   renders it as `0.0 %`.

**Gotchas.**
- Both variables are captured in the filter context at their own
  definition — `CurrentSales` never "sees" the year shift on L11. That's
  deliberate here, but it's why you cannot hoist the shared expression out
  and reuse it.
- The measure errors if the inactive ship-date relationship is removed
  from the model.
- Without "Mark as Date Table" on the calendar, a Year or Month slicer on
  the date table stays active alongside the shifted date filter and
  silently truncates `PriorSales`, usually to blank.
- Blank vs zero is asymmetric: new products show blank (good); discontinued
  products show −100% (may or may not be wanted).
- Grand total is the ratio of totals, not the sum of the row ratios —
  expected for a ratio, but worth stating.

**Worked example** — visual row = *March 2024*, no other slicers.

| Step | Value | Why |
|---|---|---|
| `CurrentSales` | 500 | Orders **shipped** in Mar-2024 (ignores what was ordered in March but shipped in April). |
| `PriorSales` | 400 | Same, for Mar-2023. |
| `IF` guard | passes | 500 is not blank. |
| `DIVIDE(500-400, 400)` | 0.25 | Displays as 25.0 %. |

---

## Example 2 — `ALLSELECTED` + `KEEPFILTERS` + `ISINSCOPE` percent-of-total

```dax
 1 | % of Visible Category Sales :=
 2 | VAR Denominator =
 3 |     CALCULATE (
 4 |         [Sales Amount],
 5 |         ALLSELECTED ( 'Product'[Category] ),
 6 |         KEEPFILTERS ( 'Product'[Status] = "Active" )
 7 |     )
 8 | VAR Numerator =
 9 |     CALCULATE (
10 |         [Sales Amount],
11 |         KEEPFILTERS ( 'Product'[Status] = "Active" )
12 |     )
13 | RETURN
14 |     IF (
15 |         ISINSCOPE ( 'Product'[Subcategory] ) || ISINSCOPE ( 'Product'[Category] ),
16 |         DIVIDE ( Numerator, Denominator )
17 |     )
```

**In one line.** Each product category's (or subcategory's) share of
active-product sales across the categories the user has selected.

**What it returns.** A ratio. Blank on the grand-total row and on any level
above Category, so the matrix doesn't show a meaningless 100%.

**Assumes.** `Product[Category]`/`[Subcategory]` used in the visual's rows
or hierarchy; `Product[Status]` exists with the literal value `"Active"`; a
`[Sales Amount]` measure.

**Walkthrough.**
1. **L2–L7 — Denominator.** Sales for **all categories the user selected in
   slicers**, ignoring which category this particular row is.
   `ALLSELECTED(Product[Category])` is the pivot: it drops the row's own
   category filter but keeps the slicer selection, which is what makes the
   percentages sum to 100% *within the visible selection* rather than
   within the whole model.
2. **L6 — `KEEPFILTERS(Status = "Active")`.** `KEEPFILTERS` makes this an
   **intersection**: active products *within* whatever status the user
   selected. Without `KEEPFILTERS` this would override a status slicer and
   force "Active" regardless of the user's choice. `"Active"` is a
   hardcoded business rule.
3. **L8–L12 — Numerator.** The same active-only sales, but with this row's
   category/subcategory filter intact — this row's own number.
4. **L14–L17.** `ISINSCOPE` asks "is this row actually representing a
   Category or Subcategory?" On the grand total neither is in scope, so the
   measure returns blank instead of a flat 100%.
5. `DIVIDE` yields blank rather than an error when the denominator is zero
   (e.g. all selected categories have no active-product sales).

**Gotchas.**
- `ALLSELECTED` is the fragile part: it removes the *last* filter created
  by context transition, not "the user's selection" as such. If this
  measure is ever wrapped in an iterator
  (`SUMX(VALUES(Product[Category]), [% of Visible Category Sales])`) or
  used inside another measure's context transition, the denominator becomes
  an intermediate context and the numbers stop making sense.
- The `"Active"` literal means a renamed status value silently zeroes the
  measure.
- Percentages will not sum to exactly 100% if the visual filters rows out
  at a different level than Category.
- Subcategory rows are divided by the **category-level-removed** total, so
  subcategory percentages are shares of the whole selection, not of their
  parent category — check whether that was the intent.

**Worked example** — slicer: Categories = {Bikes, Accessories}; matrix row
= *Bikes*.

| Step | Value | Why |
|---|---|---|
| `Numerator` | 600 | Active-product Bikes sales. |
| `Denominator` | 1000 | Active-product sales for Bikes + Accessories (the selected categories). |
| `ISINSCOPE(Category)` | TRUE | The row is a Category. |
| Result | 0.60 | 60%. On the total row: blank. |

---

## Example 3 — Per-customer semi-additive closing balance with `TREATAS`

```dax
 1 | Closing Balance :=
 2 | VAR LastDatesPerCustomer =
 3 |     ADDCOLUMNS (
 4 |         VALUES ( Customer[CustomerKey] ),
 5 |         "@LastDate",
 6 |             CALCULATE (
 7 |                 MAX ( Balances[Date] )
 8 |             )
 9 |     )
10 | VAR Result =
11 |     SUMX (
12 |         LastDatesPerCustomer,
13 |         CALCULATE (
14 |             SUM ( Balances[Balance] ),
15 |             TREATAS ( { [@LastDate] }, Balances[Date] )
16 |         )
17 |     )
18 | RETURN
19 |     Result
```

**In one line.** Total account balance at the end of the selected period,
taking each customer's own most recent reported balance rather than adding
up every daily snapshot.

**What it returns.** A currency amount. Blank when no customer has a
balance in the selected period.

**Assumes.** `Balances` is a snapshot table (one row per customer per
date); a relationship from `Balances` to `Customer`; the date filter
reaches `Balances` (via the date table, or via `Balances[Date]` directly).

**Walkthrough.**
1. **L2–L9 — `LastDatesPerCustomer`.** Builds a small table: one row per
   customer currently visible, plus that customer's latest balance date
   *within the selected period*. The `CALCULATE` on L6 is essential and is
   the subtle part: it converts the row context over `Customer` into a
   filter, so `MAX(Balances[Date])` is computed **for that one customer**
   instead of across all customers. Remove the `CALCULATE` and every
   customer gets the same global max date.
2. **L10–L17 — `Result`.** Iterates that table once per customer, and for
   each, sums the balance rows on exactly that customer's own last date.
   `TREATAS` applies the harvested date as a filter on `Balances[Date]` —
   a virtual relationship, needed because `@LastDate` is a computed value
   with no model lineage of its own. The customer filter still applies
   because iterating `LastDatesPerCustomer` retains
   `Customer[CustomerKey]`'s lineage, and L13's `CALCULATE` transitions it
   into a filter.
3. **L18–L19.** Sum across customers — additive across customers,
   non-additive across dates. That asymmetry *is* the semi-additive rule.

**Gotchas.**
- This is "last date **with data**", not calendar month end. A customer
  who last reported in week 2 contributes their week-2 balance to the
  month's closing figure. If the business means calendar month end,
  `LASTDATE('Date'[Date])` is the right pattern instead.
- Only customers visible in the current filter context are considered; a
  customer with no rows in the period contributes nothing rather than
  carrying their previous balance forward.
- Two nested context transitions plus `SUMX` over customers: performance
  degrades with customer cardinality. `TREATAS` over a computed value is
  formula-engine work.
- Totals across time will not add up (Jan + Feb ≠ Jan–Feb) — correct for a
  balance, but a common ticket.
- If a customer has multiple rows on their last date, they're all summed —
  verify the intended grain.

**Worked example** — period = Jan 2024, two customers.

| Customer | Balance rows in Jan | `@LastDate` | Contribution |
|---|---|---|---|
| A | 10 Jan → 100; 31 Jan → 150 | 31 Jan | 150 |
| B | 20 Jan → 80 | 20 Jan | 80 |
| **Total** | | | **230** (not 330 — the 10 Jan row is superseded) |

---

## Example 4 — A measure rewritten by a calculation group

This is the failure mode that the first three examples cannot show:
**the measure's own DAX text is not the whole story.** A calculation group
in the model rewrites `[Sales Amount]` at query time, and nothing in the
measure's own file hints at it.

**The base measure** (`tables/Sales.tmdl`):

```dax
1 | Sales Amount := SUM ( Sales[Amount] )
```
`formatString: \$#,0;(\$#,0)`

**The calculation group** (`tables/Time Intelligence.tmdl`):

```tmdl
table 'Time Intelligence'
    calculationGroup
        precedence: 20

        calculationItem Current = SELECTEDMEASURE()

        calculationItem YTD = CALCULATE(SELECTEDMEASURE(), DATESYTD('Date'[Date]))

        calculationItem 'YOY%' =
                DIVIDE(
                    SELECTEDMEASURE() - CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR('Date'[Date])),
                    CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR('Date'[Date]))
                )
            formatStringDefinition = "0.00%;-0.00%;0.00%"

    column 'Time Calculation'
        dataType: string
        sourceColumn: Name
```

**The naive explanation** an explainer produces reading only
`tables/Sales.tmdl` in isolation:

> "**Sales Amount** — the total of `Sales[Amount]` for whatever the visual
> is showing. Displays as currency, e.g. $500 for March 2024."

**Why that's wrong, in one line.** This model has a calculation group
(`Time Intelligence`, precedence 20). The measure's DAX is only the
innermost leaf of whatever calculation item is currently selected — reading
`tables/Sales.tmdl` alone cannot tell you what a given visual cell shows.

**What actually happens**, visual row = *March 2024* (Amounts: Mar-2023 =
400, Jan-2024 = 300, Feb-2024 = 200, Mar-2024 = 500):

| `Time Calculation` slicer | Expression actually evaluated | Value | Rendered as |
|---|---|---|---|
| nothing selected (no `noSelectionExpression` defined) | `SUM(Sales[Amount])` | 500 | `$500` |
| `Current` | `SUM(Sales[Amount])` | 500 | `$500` |
| `YTD` | `CALCULATE(SUM(Sales[Amount]), DATESYTD('Date'[Date]))` | **1,200** | `$1,200` |
| `YOY%` | `DIVIDE(SUM(Sales[Amount]) - CALCULATE(SUM(Sales[Amount]), SAMEPERIODLASTYEAR('Date'[Date])), CALCULATE(SUM(Sales[Amount]), SAMEPERIODLASTYEAR('Date'[Date])))` | **0.25** | **`25.00%`** |

**The three-way failure under `YOY%`, stated plainly:** the naive
explanation is wrong in three independent ways at once —
- **the value** (0.25, not 500),
- **the unit** (a ratio, not a currency amount), and
- **the rendered format** (`25.00%`, not `$500`) — because the calculation
  item's `formatStringDefinition` overrides the measure's own
  `formatString`.

The measure's own DAX contains no `DIVIDE`, no `SAMEPERIODLASTYEAR`, and no
`%` format anywhere. Nothing in `tables/Sales.tmdl` hints at any of it —
the transformation lives entirely in `tables/Time Intelligence.tmdl`.

**Stacking makes it worse, not better.** Add a second group `Averages`
(precedence 10) with item `Daily Average = DIVIDE(SELECTEDMEASURE(),
COUNTROWS('Date'))`, and select `YTD` alongside it. Because higher
precedence is applied outermost, the substitution is:

```dax
CALCULATE (
    DIVIDE ( SUM ( Sales[Amount] ), COUNTROWS ( 'Date' ) ),
    DATESYTD ( 'Date'[Date] )
)
```

March 2024 ⇒ `1200 / (31 + 29 + 31)` = **13.19** — not `1200 / 31` = 38.71,
and not `500 / 91` = 5.49. Swapping the two `precedence` values changes the
answer without touching one character of DAX.

**What the explanation must do differently here.**
1. Before writing any prose, grep every `.tmdl` for `calculationGroup`. If
   any exist, this warning block goes **above** the business summary, not
   folded into the gotchas at the end:
   - "This model contains 1 calculation group (`Time Intelligence`,
     precedence 20). The expression below is only the base expression —
     what this measure returns depends on which calculation item is
     selected in the visual, slicer, or filter pane."
   - "Displayed format is not guaranteed by this measure's `formatString`:
     the `YOY%` item's dynamic format string overrides it when selected."
2. Explain the base measure normally (it *is* just `SUM(Sales[Amount])`),
   but explicitly scope the explanation: "this is what the measure returns
   with no calculation item applied, or with `Current` selected."
3. For each calculation item that plausibly applies, give its own
   mini-walkthrough exactly like the base measure gets — item body, filter
   actions, format string — because from the report reader's perspective
   each item *is* a different measure.
4. If a second group is present, state the precedence stack explicitly
   (`Time Intelligence(p=20) → Averages(p=10) → [Sales Amount]`) and warn
   that reversing the two `precedence` values changes the result with zero
   DAX changes.

**Gotchas.**
- Calculation items apply at **every** measure reference, not just the
  top-level visual measure — so `[Sales Amount]` used inside another
  measure's `SUMX` is transformed too, once per iteration.
- If the group defined a `noSelectionExpression`, the measure would be
  transformed even with nothing selected — always check for this before
  assuming "no slicer = base measure".
- If the measure's own text ever contains
  `CALCULATE(…, 'Time Intelligence'[Time Calculation] = "YOY%")`, that's a
  **forced** application bypassing `precedence` entirely — the real logic
  then lives in that `CALCULATE` argument's target item, and precedence
  stacking rules no longer apply to it.
- Sideways recursion risk: if any item filters its own group's column to
  invoke another item, and that chain becomes circular, DAX **silently
  drops** the second application rather than erroring — a wrong number
  with no visible failure.
