# Pattern catalogue: shape → business meaning

Recognize the shape first; explain mechanics only where the measure deviates
from the canonical pattern. "This is the standard YoY % pattern, with one
twist: it measures by ship date" beats nine paragraphs of `CALCULATE` mechanics.

| Pattern | Recognizable shape | Business meaning |
|---|---|---|
| YTD | `CALCULATE([M], DATESYTD(Date[Date]))` or `TOTALYTD([M], Date[Date])` | Running total from 1 Jan (or fiscal start) to the end of the period shown. |
| MTD / QTD | `DATESMTD`/`DATESQTD`, `TOTALMTD`/`TOTALQTD` | Same idea, within the month/quarter. |
| PY / LY | `CALCULATE([M], SAMEPERIODLASTYEAR(Date[Date]))` or `DATEADD(…, -1, YEAR)` | The same slice of time one year earlier. |
| YoY / YoY % | `[M] - [M PY]`; `DIVIDE([M] - [M PY], [M PY])` | Growth vs last year, absolute or percentage. Blank when there's no prior-year base. |
| Running / cumulative total | `CALCULATE([M], FILTER(ALL(Date), Date[Date] <= MAX(Date[Date])))` — the `<= MAX(...)` plus `ALL`/`ALLSELECTED` on the date table is the tell | Total accumulated up to and including the current period. |
| Moving average | `AVERAGEX(DATESINPERIOD(Date[Date], MAX(Date[Date]), -N, DAY/MONTH), [M])` | Smoothed trend over the last N days/months. |
| Percent of total | `DIVIDE([M], CALCULATE([M], ALL(Dim[Col])))` (or `ALLSELECTED(...)` as denominator) | This row's share of the total. `ALL` = share of everything; `ALLSELECTED` = share of what the user selected. |
| Ranking | `RANKX(ALL(Dim[Col]), [M], , DESC, DENSE\|SKIP)` | This item's position within the list, by the measure. State the tie mode. |
| Semi-additive: closing balance | `CALCULATE([M], LASTDATE(Date[Date]))`, `LASTNONBLANK`, `CLOSINGBALANCEMONTH` | Stock/balance/headcount **at** period end — not summed across days. |
| Semi-additive: opening balance | previous period's close: `OPENINGBALANCEMONTH`, or `DATEADD(…,-1,…)` + `LASTDATE` | Position at the start of the period. |
| Growth in period | closing − opening | Change in the balance over the period. |
| Last date with data | `MAX` over the fact table with `ALLEXCEPT`, or `LASTNONBLANK(Date[Date], [M])` | Latest date that actually has data, not the calendar end. |
| Per-entity closing balance | `ADDCOLUMNS(VALUES(Dim[Key]), "@Last", CALCULATE(MAX(Fact[Date])))` then `SUMX` + `TREATAS` back onto the fact | Each entity's own latest balance, then summed — additive across entities, non-additive across time. |
| Snapshot | fact table already one row per (date, entity); measure uses `LASTDATE`/`AVERAGE` rather than `SUM` over dates | Point-in-time state, e.g. inventory level or open-ticket count. |
| Virtual relationship | `CALCULATE([M], TREATAS(VALUES(A[Key]), B[Key]))` | "Filter B by the keys currently visible in A" where no physical relationship exists (budget vs actual, cross-granularity comparisons). Preferred over legacy `FILTER(...CONTAINS...)`/`INTERSECT`. |
| Dynamic segmentation | `FILTER(ALLSELECTED(Entity), [M] between Config[Min] and Config[Max])`, then `CALCULATE([M], KEEPFILTERS(thatTable))` | Buckets entities (customers/products) by a *measure* value under current filters — an entity can move buckets between periods. Non-additive across time. |
| Static segmentation | fact/dim joined to a config table via a calculated column or a stored `TREATAS` value | Fixed bucket assignment (price band, size band) that doesn't move. |
| ABC classification | cumulative % of a running total, compared to 70/20/10-style thresholds; often `RANKX` + running total + `SWITCH` | Classifies items into A/B/C by contribution to total. |
| `SWITCH(TRUE())` rules ladder | `SWITCH(TRUE(), cond1, res1, cond2, res2, default)` | Business rules read in order — first match wins. |
| Slicer / what-if harvesting | `SELECTEDVALUE(Param[Value], default)` (or `HASONEVALUE`+`VALUES`) | Reads what the user picked in a slicer or what-if parameter and feeds it into the calculation. |
| `VALUES`/`HASONEVALUE` total-row guard | `IF(HASONEVALUE(Dim[Col]), <expr>, BLANK())` | "Only meaningful for a single item — blank out the total row" (typical for ratios, ranks, non-additive results). |
| `ISINSCOPE` hierarchy-aware totals | `SWITCH(TRUE(), ISINSCOPE(Dim[Level3]), …, ISINSCOPE(Dim[Level2]), …)` | Different calculation depending on which hierarchy level this row represents (e.g. rank only at leaf level, subtotal differently above it). |
| Currency conversion | `SUMX(VALUES(Date[Date]), CALCULATE([M] * <rate>))` or `SUMX` over currency×date with `RELATED(Rate[Rate])` | Converts amounts at the correct daily/monthly rate **before** aggregating — the iteration granularity is the business rule. |
| Budget vs actual | `TREATAS`/bridge tables aligning different granularities | Compares plan to actuals where the plan is stored at coarser granularity. |
| New vs returning customers | `EXCEPT`/`CALCULATETABLE(VALUES(Customer[Key]), …)` set differences over time windows | Counts first-time vs repeat customers. |
| Events in progress | `FILTER(Events, Events[Start] <= MAX(Date[Date]) && Events[End] >= MIN(Date[Date]))` | Open items overlapping the period (orders open, tickets unresolved). |
| Distinct count over relationship | `DISTINCTCOUNT` with bidirectional/`CROSSFILTER`, or `CALCULATE(DISTINCTCOUNT(...), <bridge>)` | Counts distinct entities in a related table. |
| Parameter table | disconnected table + `SELECTEDVALUE` + `SWITCH` | Lets the user switch metric or scenario from a slicer. |

## Pattern-name vocabulary (daxpatterns.com)

Borrow these names when a pattern matches so business readers can search for
the canonical write-up: time patterns, standard/month/week/custom
time-related calculations, comparing time periods, semi-additive
calculations, cumulative total, related distinct count, parameter table,
static segmentation, dynamic segmentation, ABC classification, basket
analysis, budget, survey, new & returning customers, currency conversion,
ranking, hierarchies, parent-child hierarchies, events in progress,
like-for-like, transition matrix.

## Using this table

- Match on shape first, deviations second. If a measure is 90% the canonical
  YoY % pattern with an extra `USERELATIONSHIP`, say "standard YoY %, but by
  ship date" and spend your explanation on the deviation, not the boilerplate.
- A pattern match does not excuse skipping the semantic checklist in
  [`dax-semantics.md`](dax-semantics.md) — name the pattern, then still call
  out every `CALCULATE` filter action, every `VAR` capture context, and every
  hardcoded literal, but do it in fewer words because the reader already knows
  the shape.
- If a calculation group is present (see [`gotchas.md`](gotchas.md)), a
  measure with none of these shapes in its own text may still *be* one of
  these patterns once the calculation item is substituted in. Pattern-match
  the effective expression, not just the stored one.
