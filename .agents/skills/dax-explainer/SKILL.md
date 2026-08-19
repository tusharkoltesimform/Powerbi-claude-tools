---
name: dax-explainer
description: >-
  Explain an existing DAX measure in plain English — a business-term summary, a
  line-by-line walkthrough in evaluation order, and the model assumptions and
  gotchas it silently depends on. Use when the user asks: "what does this
  measure do", "explain this DAX", "explain this formula in plain English",
  "document this measure", "I inherited this model", "what is this calculation
  doing", "why does this measure return the wrong number", "add descriptions to
  these measures", "write documentation for our measures". Also use before
  refactoring inherited DAX, to establish what it currently means. This skill
  EXPLAINS and DOCUMENTS; it does not rewrite or tune. For making a measure
  faster or restructuring it, use `power-bi-dax-optimization` instead. For
  authoring new measures or model changes, use `powerbi-modeling`.
metadata:
  version: 0.1.0
---

# DAX Explainer

Turn an inherited, undocumented, gnarly DAX measure into an explanation a
business analyst can read and a maintainer can trust. Output is layered:
business summary first, then mechanics, then the assumptions and gotchas.

## Scope

**In scope:** explaining what a measure returns and why; naming the pattern it
implements; surfacing hidden model dependencies; drafting `description` text for
measures; explaining why a measure returns a surprising number.

**Out of scope:** rewriting, tuning, or restructuring the measure. If the user
wants it faster or cleaner, explain first if asked, then hand off to
`power-bi-dax-optimization`. Never silently "improve" the DAX you were asked to
explain — an explanation of code the user does not have is worthless. A refactor
note is allowed only as an explicitly-labelled optional final section.

## Two failure modes that make this skill worthless

1. **Misreading DAX semantics.** A confident, wrong explanation of context
   transition, `CALCULATE` filter replacement, `ALLSELECTED`, or variable
   capture is worse than no explanation — the user will act on it. Apply
   [`references/dax-semantics.md`](references/dax-semantics.md) rules literally.
2. **Assuming the measure's text is the whole story.** Calculation groups,
   mark-as-date-table, auto date/time, dynamic format strings, and RLS all change
   what the measure returns without appearing in its expression. Run the
   [`references/hidden-influences.md`](references/hidden-influences.md) checks
   **before** writing prose, and say what you could not rule out.

## Workflow

### 1. Gather context (do not skip; degrade explicitly)

If a model is reachable (TMDL/PBIP folder in the repo, Modeling MCP, or DAX
query view), read it. See [Reading the model, not just the
measure](#reading-the-model-not-just-the-measure).

Minimum checks, in this order:

| Check | How | If you can't check it |
|---|---|---|
| Measure's own metadata | `description` (`///`), `displayFolder`, `formatString`, and whether it's a `measure` or a `column` block | Ask, or state you only have the expression |
| Referenced measures | resolve every `[Bracketed]` reference to its definition, recursively | Say "depends on `[X]`, definition not seen" — never assume it's a plain `SUM` |
| **Calculation groups** | search all `.tmdl` for `calculationGroup` | Emit the calc-group warning verbatim (see below) |
| Date table marking | date table block for `dataCategory: Time` | Say "could not confirm the date table is marked" |
| Auto date/time | `Table[Col].[Level]` in the DAX; `LocalDateTable_`/`DateTableTemplate_` tables; `__PBI_TimeIntelligenceEnabled` | Flag the `.[Level]` syntax if present — that signal is in the DAX itself |
| Relationships | `relationships.tmdl`: `isActive: false` (needed by `USERELATIONSHIP`), `crossFilteringBehavior: bothDirections`, cardinality | State as assumption |
| RLS | `roles/*.tmdl` `tablePermission` filter expressions | Note that RLS, if any, changes the numbers (never the logic) |

**Never state a model fact you did not read.** Phrase unverified model claims as
assumptions: "assumes an inactive relationship `Sales[ShipDateKey] → Date[DateKey]`
exists".

### 2. Reformat and number the listing

Reformat the measure to SQLBI/daxformatter conventions and print it with
explicit line numbers, then explain against **that** listing. Never renumber
afterwards; reference multi-line arguments as `L6–L9`.

Conventions: functions UPPERCASE with a space before `(`; columns always
table-qualified (`Sales[Amount]`), measures never (`[Sales Amount]`); one
argument per line unless the function has a single non-nested argument; leading
commas; operators start continuation lines; 4-space argument indent; `:=` for
measures.

### 3. Pattern-match before grinding mechanics

Check the shape against the [pattern table](#pattern-recognition-condensed) /
[`references/patterns.md`](references/patterns.md). If it matches a canonical
pattern, **name the pattern and explain only the deviations**. "This is the
standard YoY % pattern, with one twist: it measures by ship date" beats nine
paragraphs of `CALCULATE` mechanics.

### 4. Run the semantic checklist

Before writing prose, walk the code once for each of these and note every hit:

- context transitions present (measure reference inside an iterator; `CALCULATE`
  in a calculated column; `RELATEDTABLE`) — and context transitions *missing*
- every `CALCULATE`: which filters does each argument **replace**, remove, or
  (with `KEEPFILTERS`) intersect?
- `ALL*` family: which one, over what, and is it `ALLSELECTED`?
- every `VAR`: the filter context it was captured in
- blank behaviour: `DIVIDE` vs `/`, `IF` with no else, empty-table → BLANK
- time intelligence: prerequisites, `DATEADD` vs `PARALLELPERIOD`
- relationship modifiers: `USERELATIONSHIP`, `CROSSFILTER`
- hardcoded literals — each one is an undocumented business rule
- non-additivity (will the total row equal the sum of rows?)

### 5. Explain in layers, then flag gotchas

Use the [output template](#output-template). Length discipline: business summary
≤ 2 sentences; one walkthrough bullet per *meaningful* line, not per token;
gotchas only for issues actually present in this code.

### 6. Emit a worked numeric example

Always, unless the measure is trivial. 3–6 sample rows, round numbers (100, 200),
one named visual cell ("row = March 2024, slicer = Region North"), then a
Step | Value | Why table. This is where a wrong explanation exposes itself —
if the arithmetic doesn't work, your walkthrough is wrong, not the example.

## Output template

Fixed order. Omit a section only when it genuinely has no content.

```markdown
## `<Measure Name>`
*Folder:* <displayFolder> · *Format:* <formatString> · *Existing description:* <or "none">

⚠️ <hidden-influence warnings, if any — put these ABOVE the summary>

**In one line.** <One sentence, business terms, NO DAX function names.>

**What it returns.** <Scalar/table, data type, and what BLANK means here —
including whether blank rows disappear from visuals.>

**Assumes.** <Tables/columns/measures touched; relationships relied on; marked
date table; literals. Mark each as verified or assumed.>

**The DAX (line numbers used below).**
```dax
 1 | ...
```

**Walkthrough.** <In *evaluation order* — variables and filter arguments before
the outer expression — keyed to line numbers. Each bullet answers: what context
does this run in, and *why did the author need it*?>

**Gotchas.** <Only the ones present. Each: what breaks, and when.>

**Worked example** — <named visual cell>.
| Step | Value | Why |
|---|---|---|

**Refactor note (optional, suggestion not fact).** <Only if asked, or if
something is an outright bug.>
```

For a **context-heavy `CALCULATE` chain**, add a context ledger instead of prose:

| Step | Construct | Filter context before | Filter context after |
|---|---|---|---|
| 2 | `CALCULATE(…, SAMEPERIODLASTYEAR(Date[Date]))` | Date = Mar-2024 | Date = Mar-2023 (replaced, not narrowed) |

## Bad explanation vs good explanation

The bar: never restate syntax. A reader who wanted "SUM sums the column" could
have read the DAX. Explain **why the author needed this construct here** and
**what filter context it runs in**.

| Bad — restates syntax | Good — intent + context |
|---|---|
| "SUM sums the Amount column." | "Line 4 totals order amounts for whatever the visual is currently showing — the baseline the rest of the measure compares against." |
| "CALCULATE modifies the filter context." | "L6's `CALCULATE` is here because the author needs last year's number *while the visual is showing this year*; the `SAMEPERIODLASTYEAR` argument **replaces** the visual's date filter with the equivalent dates 12 months earlier." |
| "ALL removes filters." | "`ALL(Product[Category])` makes the denominator the total across *every* category, ignoring this row's category — that's what turns the result into a share-of-total percentage." |
| "DIVIDE divides A by B." | "`DIVIDE` instead of `/` so products with no prior-year sales return blank rather than an error — they disappear from the chart instead of showing ∞." |
| "VAR stores a value." | "`_prior` is captured **before** the `CALCULATE` below changes the filters, so it holds this period's number. Moving this line inside the `CALCULATE` would change the result." |
| "SUMX iterates the table." | "L11 iterates **once per customer** — that granularity *is* the business rule: each customer's own closing balance, then summed." |
| "KEEPFILTERS keeps filters." | "`KEEPFILTERS` makes this an intersection: active products *within* whatever status the user selected. Without it, this would override a status slicer and force 'Active' regardless." |

Non-negotiables:
- Every `CALCULATE` gets a sentence answering "which filters did this replace,
  remove, or add?"
- Every iterator gets a sentence naming the **granularity** of iteration.
- Every `VAR` gets its **capture context** named.
- Every hardcoded literal gets named as a business rule that needs manual edits.

## Pattern recognition (condensed)

Full catalogue with code shapes: [`references/patterns.md`](references/patterns.md).

| Pattern | Tell | Business meaning |
|---|---|---|
| YTD / MTD / QTD | `DATESYTD`, `TOTALYTD`, `DATESMTD`… | Running total from period start to the end of what's shown. |
| Prior year | `SAMEPERIODLASTYEAR`, `DATEADD(…, -1, YEAR)` | The same slice of time one year earlier. |
| YoY / YoY % | `[M] - [M PY]`; `DIVIDE([M]-[M PY], [M PY])` | Growth vs last year; blank with no prior-year base. |
| Running total | `FILTER(ALL(Date), Date[Date] <= MAX(Date[Date]))` | Accumulated up to and including this period. |
| Moving average | `AVERAGEX(DATESINPERIOD(…, -N, …), [M])` | Smoothed trend over the last N periods. |
| Percent of total | `DIVIDE([M], CALCULATE([M], ALL(Dim[Col])))` | Share of total. `ALL` = of everything; `ALLSELECTED` = of the user's selection. |
| Ranking | `RANKX(ALL(Dim[Col]), [M], , DESC, …)` | Position within the list by that measure. |
| Semi-additive balance | `LASTDATE`, `LASTNONBLANK`, `CLOSINGBALANCEMONTH` | Stock/balance **at** period end — not summed across days. |
| Virtual relationship | `TREATAS(VALUES(A[Key]), B[Key])` | "Filter B by keys visible in A" with no physical relationship. |
| Dynamic segmentation | `FILTER(ALLSELECTED(Entity), [M] between …)` + `KEEPFILTERS` | Buckets entities by a *measure* value; entities move buckets between periods. |
| Rules ladder | `SWITCH(TRUE(), …)` | Business rules in order; first match wins. |
| Slicer harvesting | `SELECTEDVALUE(Param[Value], default)` | Reads the user's slicer/what-if pick into the calculation. |
| Total-row guard | `IF(HASONEVALUE(Dim[Col]), …)` | "Only meaningful for a single item — blank out the total." |
| Hierarchy-aware | `ISINSCOPE(Dim[Level])` | Different calculation per hierarchy level. |
| Currency conversion | `SUMX(VALUES(Date[Date]), CALCULATE([M] * rate))` | Converts at the correct daily rate *before* aggregating. |
| Events in progress | `Events[Start] <= MAX(Date[Date]) && Events[End] >= MIN(…)` | Open items overlapping the period. |

## Gotchas (condensed)

Full catalogue with spot-and-warn wording: [`references/gotchas.md`](references/gotchas.md).

| Gotcha | Spot it | Warn |
|---|---|---|
| Unmarked date table | any time-intelligence function | Needs a dedicated, contiguous, Date-typed table marked as date table; otherwise a Year/Month filter stays active alongside the generated date filter and results are silently too small. |
| Auto date/time | `Table[Col].[Level]` syntax | That's a hidden per-column calendar, not the model's date table. Month/Quarter/Day levels carry **no year** — grouping by Month without Year sums across all years. |
| `CALCULATE` filter overrides the user | `CALCULATE(…, T[C] = "x")` with no `KEEPFILTERS` | Ignores the user's selection on that column ("always X"). |
| `ALLSELECTED` fragility | `ALLSELECTED` anywhere, esp. a denominator | Removes the *last* filter from context transition, not "the user's selection". Breaks if this measure is itself iterated or nested in another transition. |
| Unintended context transition | measure reference inside `SUMX`/`FILTER`/`ADDCOLUMNS` | Runs row by row against the model; inlining the measure's expression would change the answer. |
| Missing context transition | `SUMX(T, SUM(Fact[X]))` | Almost always a bug: total × rowcount. |
| `ALLEXCEPT` over-clearing | `ALLEXCEPT(Fact, …)` | Clears the **expanded** table — related dimensions too. |
| Variable captured elsewhere | filter-sensitive `VAR` used inside a later `CALCULATE` | It is **not** re-evaluated. If the author expected it to be, that's the bug. |
| BLANK vs 0 | `IF` with no else; `COUNTROWS(FILTER(…))`; `DIVIDE(a,b,0)` | Blank rows vanish from visuals; `0` keeps them and makes "no data" look like zero performance. |
| `PARALLELPERIOD` on partials | `PARALLELPERIOD` | Returns the **whole** shifted period — partial month vs full month. |
| Hardcoded literals | `"Red"`, `2023`, `0.15`, `DATE(2024,1,1)` | Business rule frozen in code; a renamed value silently zeroes the measure. |
| `USERELATIONSHIP` | `USERELATIONSHIP(a,b)` | The inactive relationship must exist or the measure errors; the modifier filters nothing by itself; broken in calculated columns. |
| RLS present | `roles/*.tmdl` has filters | `ALL`/`REMOVEFILTERS` does **not** bypass RLS. Totals are totals *of the rows this user may see* — so percent-of-total can read 100% at the grand total. |
| Non-additive in a total | ratios, `RANKX`, `DISTINCTCOUNT` | Grand total ≠ sum of rows. Correct, but ticket-generating. |
| `LASTDATE` as a scalar | comparisons against `LASTDATE(…)` | Returns a one-row table; `MAX` was probably meant. |
| Calculated column, not measure | it's a `column` block in TMDL | Row context, no filter context, evaluated at refresh — the same expression means something else. |

## Reading the model, not just the measure

**Trap: measures can live in ANY `.tmdl` file.** TMDL allows partial
declaration, so `tables/Sales.tmdl` may not hold all Sales measures. Always
search every `.tmdl` for `measure '<Name>'` / `measure <Name>` rather than
opening the table file you expect.

TMDL layout and where DAX hides:

| Location | What to read |
|---|---|
| `tables/*.tmdl` | `measure`, `column` (calculated columns), `partition`, `calculationGroup` blocks |
| any `*.tmdl` | measures via partial declaration — grep, don't assume |
| `relationships.tmdl` | `isActive: false`, `crossFilteringBehavior`, cardinality, `fromColumn`/`toColumn` |
| `roles/*.tmdl` | `tablePermission` filter expressions — **this is RLS, and it changes the numbers** |
| `model.tmdl` | `discourageImplicitMeasures`, `selectionExpressionBehavior`, `annotation __PBI_TimeIntelligenceEnabled` |
| `expressions.tmdl`, `functions.tmdl` | shared M expressions; DAX UDFs |
| `cultures/` | translated captions (business vocabulary worth borrowing) |

Reading rules: `///` immediately above an object is its description (no blank
line between); non-expression properties use `:`; a multi-line expression is
indented one level deeper than the properties; triple-backtick blocks are
verbatim; bare `isHidden` means true; names are single-quoted if they contain
whitespace or `.`/`=`/`:`/`'`.

**Find calculation groups:** grep all `tables/*.tmdl` for `calculationGroup`.
If any exist, read [`references/hidden-influences.md`](references/hidden-influences.md)
before explaining anything. Also grep the measure's own text for
`'<Group>'[<Col>] = "<Item>"` — that means its real logic lives in another file.

**Check date table marking:** look for `dataCategory: Time` on the date table.
Report it as "appears marked / does not appear marked"; the exact TMDL property
recording *which column* was marked is not confirmed, so treat column
identification as best-effort and never assert a property name you haven't seen
in the file.

**Runtime introspection** (DAX query view / DAX Studio / Modeling MCP
`dax_query_operations`) when a live model is reachable:

```dax
EVALUATE INFO.CALCDEPENDENCY ()      -- what this measure depends on, and what depends on it
EVALUATE INFO.CALCULATIONGROUPS ()   -- groups and their precedence
EVALUATE INFO.CALCULATIONITEMS ()    -- item Name, Expression, FormatStringDefinitionID, Ordinal
EVALUATE INFO.MEASURES ()            -- measure expressions and format strings
EVALUATE INFO.TABLES ()              -- reveals hidden LocalDateTable_* auto date/time tables
```

`INFO.CALCULATIONGROUPS`/`INFO.CALCULATIONITEMS` map to the
`$System.TMSCHEMA_CALCULATION_GROUPS` / `..._ITEMS` DMVs. None of the `INFO.`
functions work inside calculated tables or columns. Best verification of a
worked example: run the measure with `DEFINE`/`EVALUATE` against the real model
and compare.

## Reference routing

| File | Read when |
|---|---|
| [`references/dax-semantics.md`](references/dax-semantics.md) | **Always, before writing any walkthrough.** Context transition, `CALCULATE` filter replacement, `ALL*`, variables, expanded tables, blanks, time intelligence, iterators — with the "don't say X, say Y" corrections. |
| [`references/hidden-influences.md`](references/hidden-influences.md) | **Always, during context gathering.** Calculation groups and precedence, dynamic format strings, mark-as-date-table, auto date/time, RLS interaction, plus the exact warning lines to emit. |
| [`references/patterns.md`](references/patterns.md) | Naming the pattern; the measure looks canonical; you need business vocabulary for a shape. |
| [`references/gotchas.md`](references/gotchas.md) | Writing the Gotchas section; a checklist hit needs precise warning wording. |
| [`references/worked-examples.md`](references/worked-examples.md) | Before your first explanation in a session — these set the quality bar and the exact tone to imitate. |

---

## The `planning/` folder

**Only write a document when documenting a model or a set of measures.** A single "what does this do?" is answered in chat. Write it up when the output is documentation someone will refer back to — inheriting a model, or drafting `description` text across many measures.

### Read it before you start

`planning/` is the project's shared memory. Other skills write what they
learned there, and this skill is expected to pick it up rather than re-derive
it or contradict it.

Before doing anything else:

1. **List `planning/`.** If it doesn't exist, there's no prior context — carry on.
2. **Read `planning/INDEX.md`** if present. It's a one-line-per-document table,
   the cheapest way to see what already exists.
3. **Read the documents relevant to this task** — see the table below.
4. **Say what you found and used**, in one line. If a document exists and you
   deliberately ignored it, say why. Silently ignoring prior work is how two
   skills end up building contradictory things.

Respect provenance labels in what you read. Documents mark findings *verified*
vs. *inferred*, and record sample sizes and open questions. Never promote an
inference to a fact just because it appears in a file — and never treat a
document's open questions as answered.

Documents can be stale. If one describes a model, database, or report that no
longer matches what you can observe, **what you can observe wins** — and the
discrepancy is worth reporting, since it means either the document is out of
date or something changed unexpectedly.

**Documents worth reading for this skill:**

| Document | Why it matters here |
|---|---|
| `requirements-*.md` | the *intended* KPI definition — the gap between it and the DAX is the most valuable thing you can report |
| `model-review-*.md` | relationships, date-table marking, and calculation groups that change what a measure returns |
| `rls-design-*.md` | RLS changes the numbers a measure returns without appearing in its expression |

### Write your output here

```
planning/measure-documentation-<model>.md
```

Create `planning/` in the project root if it doesn't exist. Slugify the name
part (lowercase, hyphens).

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous
version was preserved. These documents are a record of what was known when;
overwriting destroys that.

### Every document starts with this header

```markdown
> **Written by:** `dax-explainer` · **Date:** <YYYY-MM-DD>
> **Based on:** <the evidence used — live model, database via MCP, planning/x.md, client brief>
> **Status:** <draft / reviewed with user / superseded by planning/y.md>
> **Related:** <sibling planning/ documents>
```

Without that header a reader can't tell how much to trust the contents or
whether something newer has replaced it.

### Update the index

Append one line to `planning/INDEX.md` (create it with this header if absent):

```markdown
# Planning Index

| Date | Document | Written by | Status | Summary |
|------|----------|------------|--------|---------|
```

One line, one document, newest last. This is what the next skill — and the
person running it — reads first.

### Tell the user — before and after

**Never write silently.** A file the user doesn't know exists is worse than no
file: they will re-ask for the work, and a later skill will find a document
nobody has reviewed and treat it as agreed.

**Before writing**, say so in one line, naming the path:

> *"Writing this up to `planning/<the-file>.md`."*

If this skill only writes conditionally, this is also the moment to say *why*
it warrants a document rather than an inline answer.

**After writing**, confirm with:

- the **path**, so they can open it
- a **3–5 line summary** — the headline finding and the biggest open item
- **what else changed** — the index line added, or a prior version preserved
- the **suggested next step**, naming the skill and the scope

Never paste the whole document back into chat. Writing it to disk was the
point; repeating it burns the context the file exists to save.
