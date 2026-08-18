# Gotcha catalogue: spot it, warn about it

Full list. Use the condensed table in SKILL.md as an index; use this file for
the precise wording to lift into a Gotchas section. Only emit a warning for a
gotcha actually present in the code or model — never pad the list.

## Core DAX gotchas

| Gotcha | Spot it in code | Warn |
|---|---|---|
| Unmarked / missing date table | any `DATESYTD`, `SAMEPERIODLASTYEAR`, `DATEADD`, `TOTALYTD`, `DATESMTD`/`DATESQTD`, `DATESINPERIOD`, `PARALLELPERIOD`, `DATESBETWEEN` | Time intelligence needs a dedicated, contiguous, Date-typed date table marked as date table. Without that marking, a Year/Month filter on the calendar stays active alongside the generated date filter and results are silently too small. |
| Time intelligence over the wrong date column | a fact-table date column (not the date table's key) passed to a TI function; or `.[Level]` hierarchy syntax | TI functions want the date table's key column. A fact-table date column has no "Mark as Date Table" behaviour; auto date/time creates a hidden per-column calendar instead (see below) and ignores the real one. |
| `DATEADD` vs `PARALLELPERIOD` on partial periods | `PARALLELPERIOD` present | Returns the **whole** shifted period regardless of how partial the current selection is — an MTD-style visual ends up comparing a partial month to a full month. |
| `CALCULATE` filter silently overriding the visual | `CALCULATE(…, Table[Col] = "x")` with no `KEEPFILTERS` | This ignores the user's selection on that column — it means "always X". A slicer on that column will appear to do nothing. |
| `ALLSELECTED` fragility | `ALLSELECTED` anywhere, especially in a denominator | Means "the user's selection minus the current row's grouping", not "the user's selection" as such — it removes only the *last* filter created by context transition. Breaks or reads as nonsense if this measure is itself iterated (`SUMX(T, [M])`) or nested inside another context transition. |
| Unintended context transition | measure reference inside `SUMX`/`FILTER`/`ADDCOLUMNS`; `CALCULATE` inside a calculated column; `RELATEDTABLE` | Evaluates row by row against the model, and inlining the measure's expression in place of the reference would change the answer. Cost rises with the width of the iterated table. |
| Missing context transition | `SUMX(T, SUM(Fact[X]))` — a bare aggregate inside an iterator, no `CALCULATE`/measure reference | Almost always a bug: same total repeated per row and summed, i.e. total × rowcount. |
| `ALLEXCEPT` over-clearing | `ALLEXCEPT(Fact, …)` | Clears filters on the **expanded** table, so related dimensions reachable many-to-one lose their filters too — usually more than the author intended. |
| `/` instead of `DIVIDE` | any `/` on a measure-derived denominator | Division by zero or blank returns Infinity or an error that surfaces in the visual, instead of a controlled blank. |
| `DIVIDE` masking data problems | `DIVIDE(a, b, 0)` | The `0` alternate makes "no data" look like "zero performance" and keeps the row visible; a blank alternate would hide it. State explicitly which behaviour was chosen. |
| BLANK vs 0 | `IF` with no else; `COUNTROWS(FILTER(…))`; numeric `SWITCH` branches | Blank rows vanish from visuals entirely; `BLANK() = 0` is TRUE but `BLANK() == 0` is FALSE; an empty table converts to BLANK, not 0, and can break a downstream comparison. |
| Hardcoded literals | `"Red"`, `2023`, `0.15`, `"USD"`, `DATE(2024,1,1)` | A business rule frozen in code. Name each literal and what it assumes — a renamed value silently zeroes or breaks the measure. |
| `USERELATIONSHIP` prerequisites | `USERELATIONSHIP(a, b)` | The inactive relationship must already exist in the model or the measure errors. The modifier filters nothing by itself — the visual's existing filter is what flows through the swapped relationship. Broken in calculated columns: context transition happens before `CALCULATE` modifiers apply, so `LOOKUPVALUE` is the correct substitute there. |
| `CROSSFILTER`/bidirectional relationships | `CROSSFILTER(..., Both)`, or the model has bidirectional relationships | Ambiguity risk; can produce unexpected totals; cannot override propagation where RLS applies. |
| RLS interaction (measure may **misbehave**, not "leak") | `ALL`/`REMOVEFILTERS` used over a table carrying RLS; a percent-of-total or grand-total pattern in a secured model | `ALL`/`REMOVEFILTERS` can **never** bypass row-level security — RLS is applied outside the measure, on every query, and a DAX expression cannot even detect it's enforced. So a "grand total" or percent-of-total built this way is the total *of the rows this user may see*, not the whole business; it can read 100% at what looks like a report-wide total. Frame this as the measure misbehaving under RLS, never as RLS being bypassed or leaking. |
| Measures that traverse relationships | `RELATED`, `TREATAS`, virtual relationships, `LOOKUPVALUE` | RLS propagates only through **active** relationships; `LOOKUPVALUE` bypasses relationship propagation entirely, which is why it's discouraged as an RLS workaround. Filters applied on one table may not reach a table connected only virtually. |
| Non-additive result in a total row | ratios, `RANKX`, `DISTINCTCOUNT`, dynamic segmentation without a `HASONEVALUE`/`ISINSCOPE` guard | The grand total won't equal the sum of the rows — correct behaviour, but a common source of tickets. |
| Performance smells (mention, don't fix — that's `power-bi-dax-optimization`'s job) | `FILTER` over a fact table; nested iterators (`SUMX(SUMX(…))`); `SUMX` over a fact table calling a measure; many `CALCULATE`s over wide tables; `DISTINCTCOUNT` with bidirectional filters; iterating `VALUES` of a high-cardinality column; `TREATAS` over a computed value | Worth one line explaining *why* it's slow — context transition over a wide table, `FILTER(Fact, …)` materializing a table, formula-engine-bound `TREATAS`. |
| Circular-dependency risk | `CALCULATE`, a measure reference, `VALUES`, or `ALL` inside a **calculated column** | Makes the column depend on all columns of the table (via context transition) or on the relationship's blank row. Documented fixes: `ALLEXCEPT(Table, Table[Key])`, `DISTINCT` instead of `VALUES`, `ALLNOBLANKROW` instead of `ALL`. |
| Variable captured in the wrong context | a filter-sensitive `VAR` used inside a later `CALCULATE` | It is **not** re-evaluated — a variable is computed once, in the filter context where it's defined. If the author expected the later `CALCULATE` to change it, that's the bug. |
| `LASTDATE`/`FIRSTDATE` used as scalars | comparisons against `LASTDATE(...)` | They return one-row **tables**, not scalars; `MAX`/`MIN` are usually what was meant. |
| Ranking ties/precision | `RANKX` on a Decimal-typed measure | Floating-point ties give unexpected ranks. State whether `SKIP` (default) or `DENSE` is in effect; recommend `RANK`, a Currency data type, or explicit rounding if precision matters. |
| Filter argument referencing the outer context | `CALCULATE([M], Date[Date] = MAX(Date[Date]))` | The `MAX` is evaluated in the *outer* filter context, before the new filter is applied — usually intended, but state it explicitly since it looks self-referential. |

## Calculation-group gotchas

Applies whenever `grep -l 'calculationGroup' tables/*.tmdl` finds anything.

| Gotcha | Spot it in code | Warn |
|---|---|---|
| The measure's DAX is only the innermost leaf | any calculation group exists in the model | The expression shown is only the **base** expression. What the measure actually returns depends on which calculation item is selected in the visual, slicer, or filter pane — reading the measure's DAX alone cannot tell you the value on a given visual. |
| Silent application via `noSelectionExpression` | the calc-group table defines `noSelectionExpression` | The measure is transformed **even when the user has selected nothing** — e.g. automatic currency conversion applied by default. |
| Measure filters the calc-group column directly, bypassing precedence | the measure's own text contains `CALCULATE(…, '<Group>'[<Col>] = "<Item>")` | The measure's real logic lives in the calculation-group table's `calculationItem` block, not in the measure shown. This also **bypasses `precedence`** — the application order is fixed by this code, not by the model's normal highest-precedence-outermost rule. |
| Multi-group stacking order | ≥2 calculation groups can be in filter context at once | Higher `precedence` is applied **outermost**. State the stack explicitly: `<group>(p=..) → <group>(p=..) → [measure]`. Reversing precedence changes the numeric result even though no DAX changed — a YTD-over-Daily-Average example: with Time Intelligence (p20) outermost, the day count is also YTD; reversed, it's YTD sales over a fixed 31 days. |
| Per-measure branching inside an item | item body uses `ISSELECTEDMEASURE(...)`, `SELECTEDMEASURENAME()`, or `ISNUMERIC(SELECTEDMEASURE())` | The same calculation item transforms some measures and passes others through unchanged. State, for *this* measure specifically, whether it falls in the transformed branch, the pass-through branch, or can't be determined statically. |
| Sideways recursion, silently suppressed | a calculation item filters its own group's column (`'<Group>'[<Col>] = "<OtherItem>"`), or a measure referenced inside an item does the same indirectly | Allowed once; a circular chain is not supported, and when the engine detects one, it **silently drops** the second application rather than erroring. The result is a wrong number with no visible error — flag this as a real risk whenever sideways recursion is present. |
| Format string is not what the measure's `formatString` says | any calculation item defines `formatStringDefinition` | A calculation item's dynamic format string overrides the measure's own `formatString`, and beats a measure-level dynamic format string too. Do not use the measure's `formatString` alone to anchor the business summary in a model with calculation groups. |
| Time-intelligence prerequisites live in the calc group, not the measure | a calculation item does `DATESYTD`/`SAMEPERIODLASTYEAR`/etc. | A measure with zero date functions in its own text can still be a YTD number. The marked-date-table requirement is imposed by the item. |
| Non-numeric measure + arithmetic item | an item applies `+`/`*`/`DIVIDE` to `SELECTEDMEASURE()` without an `ISNUMERIC` guard | Produces `Cannot convert value ... of type Text to type Numeric` for text-returning measures. |
| Variant data type side effects | any calculation group exists in the model | All measures are exposed as the variant data type once a calculation group is added, which can break other measures reusing this one inside a dynamic format string. |
| `ALLSELECTED` under a calculation-group wrapper | a measure containing `ALLSELECTED`, itself wrapped by a calculation item and referenced inside an iterator | ⚠️ Reasoned corollary, not independently sourced: the calc item adds an extra layer of `CALCULATE` the author never wrote, so the existing `ALLSELECTED` fragility gets an additional nesting level. Flag it as a risk; don't assert a specific resulting number without checking. |
| Implicit measures unaffected | a request to explain a drag-and-drop ("Values well") aggregation in a model with calculation groups | Calculation items never apply to implicit measures — only explicit measures are affected. |

## Auto date/time gotchas

| Gotcha | Spot it in code | Warn |
|---|---|---|
| Hidden per-column calendar, not the real date table | `Table[DateColumn].[Year\|Quarter\|Month\|MonthNo\|QuarterNo\|Day\|Date]` syntax anywhere in the measure; model annotation `__PBI_TimeIntelligenceEnabled = 1`; tables named `LocalDateTable_<guid>` / `DateTableTemplate_<guid>` | This references Power BI's hidden auto date/time table for that column, not the model's real date table. Each date column gets its own private calendar, so a filter here does not propagate to other fact tables, and this cannot be validly compared against time intelligence built on the real calendar. |
| Calendar-year only, no fiscal support | same signals as above | Auto date/time calendars are strictly calendar-year (1 Jan–31 Dec) with no week columns and no customization — any fiscal-year reading of this measure is wrong. |
| Month/Quarter/Day carry no year | `.[Month]`, `.[Quarter]`, or `.[Day]` used without also filtering/grouping by `.[Year]` | These levels don't include the year. If the visual groups by Month without also constraining Year, the value silently sums that month **across every year** — a frequent "the numbers are too big" bug. |
| All-or-nothing / breaks on toggle | any of the above signals present | Auto date/time is enabled per model, not per column; turning it off **deletes** the hidden tables and breaks any visual or measure built on them. |

## RLS reading note

When reading `roles/*.tmdl`: a dynamic rule using `USERNAME()` that falls
through to `TRUE()` on an unexpected value (e.g.
`IF(USERNAME()="Worker", [Type]="Internal", TRUE())`) returns **all rows**
for any user who doesn't match the expected branch — worth flagging as a
modeling risk when present, separate from the "measure misbehaves under RLS"
gotcha above.
