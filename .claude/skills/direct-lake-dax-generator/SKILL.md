---
name: direct-lake-dax-generator
description: >-
  Write and rewrite DAX measures for Fabric Direct Lake semantic models,
  optimizing for Direct Lake's real cost profile — per-column on-demand
  transcoding, join-index builds, and Delta table layout — and deciding when a
  calculation should not be DAX at all but a materialized Delta column or a
  Spark/T-SQL transformation. Use when the user says: "write a DAX measure for
  Direct Lake", "optimize this measure for Direct Lake", "my Direct Lake measure
  is slow", "should this be a calculated column", "can I add a calculated column
  in Direct Lake", "push this upstream", "precompute this in the lakehouse",
  "why is my Direct Lake report slow on first load", "cold cache Direct Lake",
  "reduce columns my measure touches". Prefer `power-bi-dax-optimization` for
  Import/DirectQuery-mode DAX tuning with no Direct Lake involved. Prefer
  `direct-lake-fallback-checker` when the question is "is my model falling back
  to DirectQuery and why" rather than "how should this measure be written".
metadata:
  version: 0.1.0
---

# Direct Lake DAX Generator

## What is actually different about Direct Lake

Set this mental model before giving any advice; the rest of the skill only makes
sense on top of it.

1. **Same engine.** Direct Lake DAX is executed by the same VertiPaq/VertiScan
   engine as Import mode. There is **no Direct Lake DAX dialect**, and no
   documented list of DAX functions banned in Direct Lake measures. SQLBI's
   position is that DAX optimization technique, metrics and tools are *identical*
   to Import. Never tell the user a function is "unsupported in Direct Lake"
   unless it is one of the **model-object** limits below (calculated columns,
   calculated tables, partitions, user-defined aggregations) — those are object
   limits, not expression limits.
2. **Plus a second cost layer that does not exist in Import: transcoding.**
   MS Learn: *"Direct Lake semantic models load data from OneLake only when a
   query requests a column for the first time. This on-demand data loading
   process is known as transcoding."* Loading granularity is the **entire
   column**, all segments — a measure filtered to one day still pulls the whole
   column the first time. Direct Lake *"doesn't use delta\Parquet statistics for
   row group\file skipping to optimize data loading."*
3. **So a Direct Lake measure has two costs:** (a) the usual FE/SE cost, and
   (b) a column-acquisition cost. Rule of thumb for (b): cold cost scales roughly
   with `C + 2R`, weighted heavily by high-cardinality and string columns, where
   `C` = distinct data columns referenced (directly, via nested measures, via
   relationships, via format strings, via RLS) and `R` = distinct relationships
   traversed (each relationship costs a join-index build plus the FK dictionary
   plus the PK segments). *This weighting is a heuristic synthesized from the
   documented bootstrap tasks, not a published formula — use it to rank
   candidates, then measure.*
4. **Warm Direct Lake ≈ Import.** MS Learn: *"When Direct Lake loads
   dictionaries, column segments, and join indexes, it reaches the warm state
   with query performance that's on par with import mode."* All of this skill's
   Direct-Lake-specific value lives in the **cold→warm transition** and in the
   capability limits. Once warm, apply ordinary DAX optimization.
5. **The DAX is frequently not the problem.** MS Learn: *"The data layout in your
   Parquet files is as important for query performance as a good semantic model
   design and well-tuned data analysis expression (DAX) measures."* Be willing to
   say "your DAX is fine; your Delta table has thousands of tiny row groups" or
   "V-Order is off." See [`references/delta-layout.md`](references/delta-layout.md).

Residency vocabulary to use with the user (MS terms): **cold** (VertiPaq store
empty), **semiwarm** (some segments/join indexes dropped, e.g. after framing or
memory pressure), **warm** (needed columns resident), **hot** (resident + VertiScan
caches hit). Also: `RowNumber` is always resident, so `COUNTROWS`-style measures
need zero column loads — the cheapest possible Direct Lake measure.

## Scope

- **In scope:** writing new measures, rewriting existing measures, deciding
  DAX-vs-upstream, Delta-layout fixes that change measure cost, benchmarking a
  rewrite honestly.
- **Out of scope:** diagnosing why a model falls back to DirectQuery. Hand off to
  **`direct-lake-fallback-checker`** for the fallback cause catalogue and repair.
  This skill carries only the minimum fallback awareness needed to avoid
  *authoring* something that breaks Direct Lake.

## Must / Prefer / Avoid

### MUST
- Establish the **flavor** (Direct Lake on OneLake vs Direct Lake on SQL) before
  any recommendation that depends on it. See below.
- Enumerate the column and relationship dependency set of any measure you write
  or rewrite (`INFO.CALCDEPENDENCY()`), and report `C`/`R`/high-cardinality count.
- Label every performance claim as either **documented** or **heuristic to verify
  by measurement**. Most "slow on Direct Lake" patterns in this skill are reasoned
  from documented transcoding/join-index mechanics, not independently benchmarked.
- Compare like-for-like cache states when claiming a rewrite is faster.

### PREFER
- Aggregating a precomputed column over iterating and multiplying columns.
- Integer surrogate keys and low-cardinality/boolean columns.
- Physical relationships over `TREATAS` / `LOOKUPVALUE` / `INTERSECT`.
- `VAR` reuse — standard DAX hygiene, unchanged in Direct Lake.
- Pushing row-level and string-derivation logic upstream into the gold layer.

### AVOID
- Proposing a **calculated column** over Direct Lake columns — unsupported on
  both flavors. Proposing a **calculated table** over Direct Lake tables — hard
  no on Direct Lake on SQL; preview-only on Direct Lake on OneLake.
- Proposing a table sourced from a **non-materialized SQL view** — a documented
  fallback condition.
- Claiming `FILTER(...)` vs a direct column predicate changes *column residency*.
  Chris Webb's empirical finding: for additive measures they load identical
  columns. It changes the query plan (a real, Import-equivalent concern), not the
  load cost. Be precise about which of the two costs a rewrite improves.
- Inventing DMV names, function names, or performance numbers.

## Establish the flavor first

Ask, or detect via `sempy_labs.directlake.get_direct_lake_sources(dataset)`.

| | Direct Lake on OneLake | Direct Lake on SQL analytics endpoint |
|---|---|---|
| DirectQuery fallback | **Not supported** — runs exclusively `DirectLakeOnly` | Supported; `Automatic` by default |
| Guardrail breach | Refresh **fails**, model unqueryable until Delta tables are optimized | Falls back to DirectQuery if enabled; refresh succeeds with a warning, queries slower |
| Calculated tables | Yes (preview) | No, except calculation groups / what-if / field parameters |
| Auto date/time | Supported | **Not** supported |
| Composite models | Yes (can add Import-mode tables in web modeling) | Not supported |
| `DirectLakeBehavior` property | Not applicable | Applicable — see benchmarking |

Consequences for advice: on **OneLake**, fallback advice is moot — the failure
mode is a hard error, and guardrail breaches are outages, not slowdowns. On
**SQL**, the risk is silent degradation. The Import-mode escape hatch for an
analyst without lakehouse write access exists **only** on OneLake.

## Workflow

1. **Establish flavor and capacity.** Flavor per the table above. SKU via
   `sempy_labs.get_sku_size()`; guardrails via
   `get_directlake_guardrails_for_sku(sku)`. Max Memory is a **paging** limit, not
   a guardrail — MS Learn notes it *"can have a performance impact if the amount
   of data is large enough to cause excessive paging"*. On a small SKU, a
   column-greedy measure can thrash: load → evict → reload.
2. **Understand the model and the columns involved.** Get table/column names,
   data types, cardinality, and relationships. For an existing measure, run
   `EVALUATE INFO.CALCDEPENDENCY()` and `EVALUATE INFO.STORAGETABLECOLUMNS()`
   (check `DICTIONARY_ISRESIDENT`) to see the real dependency and residency set.
   Never guess column names.
3. **Lint before authoring.** `show_unsupported_direct_lake_objects(dataset)`
   should return empty. If the model already contains unsupported objects, resolve
   those before attributing slowness to the measure.
4. **Check the table layout before touching the DAX.** V-Order enabled? Row
   groups ≥1M rows? File/row-group counts within the SKU guardrail? Destructive
   update pattern? `labs.delta_analyzer(table_name)` and
   `labs.get_delta_table_history(table_name)` answer all four. If V-Order is off,
   fix that first — it is worth 40–60% on cold-cache Direct Lake queries and is
   **disabled by default in new Fabric workspaces**. See
   [`references/delta-layout.md`](references/delta-layout.md).
5. **Write or rewrite the measure.** Apply the anti-pattern table below; full
   catalogue in [`references/anti-patterns.md`](references/anti-patterns.md).
   Minimize the **worst-case** column set, not the common path — a `SWITCH` with
   six branches statically depends on the union of all six branches' columns
   (whether an untaken branch's column is actually *loaded* at runtime is
   undocumented; verify with `DICTIONARY_ISRESIDENT` before asserting either way).
6. **Decide DAX vs upstream.** Run the decision table below; depth and worked
   examples in [`references/upstream-vs-dax.md`](references/upstream-vs-dax.md).
   If the answer is upstream, emit the actual Spark SQL / T-SQL, not a suggestion.
7. **Verify by measurement.** Benchmark cold **and** warm, both versions, and
   report both. Prove no fallback. See
   [`references/benchmarking.md`](references/benchmarking.md). Do not claim a win
   from a single hot-cache run.

## Routing table

| File | When to read |
|---|---|
| [`references/anti-patterns.md`](references/anti-patterns.md) | Full anti-pattern catalogue with before/after DAX, classified HARD / FALLBACK / SLOW-DL / SLOW-ANY, plus the supported-but-nuanced features (calc groups, field parameters, dynamic format strings) |
| [`references/upstream-vs-dax.md`](references/upstream-vs-dax.md) | Deciding whether a calculation belongs in a measure, a materialized Delta column, or a Spark/SQL transformation — decision tree, criteria table, the "don't materialize this" counter-list, worked examples |
| [`references/delta-layout.md`](references/delta-layout.md) | "Fix the table, not the DAX" — V-Order, `OPTIMIZE`/`VACUUM`, row groups, partitioning, Liquid Clustering, update patterns, gold-layer target layout, guardrails per SKU |
| [`references/benchmarking.md`](references/benchmarking.md) | Cold/semiwarm/warm/hot protocol, the `clearValues`→`full` requirement, `DirectLakeBehavior`, verification toolkit (`TABLETRAITS()`, `INFO.*`, DMVs, `sempy_labs`, DAX Studio, Performance Analyzer) |

## Core anti-pattern table (condensed)

Classes: **HARD** = unsupported/errors. **FALLBACK** = documented fallback trigger
(SQL flavor) / hard failure (OneLake flavor). **SLOW-DL** = valid DAX,
disproportionately worse cold on Direct Lake — *heuristic, reasoned from
documented mechanics; verify by measurement*. **SLOW-ANY** = classic DAX
inefficiency, equally bad in Import — do not mislabel as Direct-Lake-specific.

| Anti-pattern | Class | Why | Direct Lake-safe rewrite |
|---|---|---|---|
| `Sales[Margin] = Sales[Amount] - Sales[Cost]` as a **calculated column** | HARD | Calculated columns referencing Direct Lake columns are not supported on either flavor | If additive, make it a measure: `Margin := SUM(Sales[Amount]) - SUM(Sales[Cost])`. Otherwise materialize the column upstream |
| **Calculated table** over Direct Lake tables: `ProductAgg = SUMMARIZE(Sales, Product[Cat], "T", SUM(Sales[Amt]))` | HARD (SQL) / preview (OneLake) | Not supported on Direct Lake on SQL except calc groups, what-if and field parameters | Build the aggregate as a real Delta table in the gold layer and relate it |
| Table over a **non-materialized SQL view** | FALLBACK | Named fallback condition; explicitly unsupported for Direct Lake on OneLake tables | `CREATE TABLE … AS SELECT`, or a lakehouse materialized view (creates Delta tables) |
| `Rev = SUMX(Sales, Sales[Qty] * Sales[Price] * (1 - Sales[Disc]) * RELATED(Rate[FX]))` | SLOW-DL | Cold-loads 3 fact columns + FK dictionary + PK segments + a join index — 5+ acquisitions where Import has 0; high-cardinality `Price`/`Disc` amplify the dictionary merge | Precompute the row-level product upstream into one column: `Rev = SUM(Sales[NetAmountUSD])`. Highest-leverage rewrite in Direct Lake |
| `SUMX(ADDCOLUMNS(SUMMARIZE(Sales, Sales[OrderID]), "@amt", CALCULATE(SUM(Sales[Amount]))), [@amt])` | SLOW-DL | `Sales[OrderID]` is usually the model's highest-cardinality column; materializing it forces the largest dictionary merge and a huge FE intermediate | Aggregate at a lower grain, or build the per-order grain as a Delta table. Prefer `KEEPFILTERS` over materialization |
| `DISTINCTCOUNT(Sales[CustomerEmail])` | SLOW-DL | Whole high-cardinality **string** column must be transcoded; strings compress worst and the global-dictionary merge dominates | `DISTINCTCOUNT(Sales[CustomerKey])` on an integer surrogate; or `COUNTROWS(Customer)` under filter context if a real dimension exists |
| `CONCATENATEX(VALUES(Store[City]), UPPER(LEFT(Store[City],3)), ", ")` | SLOW-DL | Loads a string column then does per-value FE work with no SE push-down | Derive a low-cardinality `CityCode` column upstream and reference it. Derived string attributes belong upstream |
| `CALCULATE([Sales], TREATAS(VALUES(Budget[ProductCode]), Product[ProductCode]))` as a relationship substitute | SLOW-DL | Materializes distinct values of a usually high-cardinality string column on both sides in the FE, instead of using a prebuilt join index | Physical relationship on integer keys, then `CALCULATE([Sales])`. Where no relationship is possible, keep `TREATAS` but push a matching **integer** key upstream |
| `SUMX(Sales, Sales[Amt] * LOOKUPVALUE(FX[Rate], FX[Date], Sales[Date]))` | SLOW-DL | Per-row lookup, no join index, loads both key columns and the value column, all in the FE | Relationship + `RELATED`; better, resolve the rate upstream into `Sales[AmtUSD]` |
| `CALCULATE(SUM(Sales[Amount]), FILTER(ALL(Sales), Sales[Amount] > 100 && LEN(Sales[Notes]) > 5))` | SLOW-DL | `FILTER(ALL(fact), …)` defeats SE push-down and drags a wide string column into memory | Upstream boolean flag: `CALCULATE(SUM(Sales[Amount]), Sales[IsFlagged] = TRUE())`. Boolean columns are the cheapest thing Direct Lake can load |
| **Bi-directional** cross-filtering | SLOW-DL *(unverified for Direct Lake specifically — extrapolated from the documented join-index rule; a well-documented Import hazard regardless)* | Filter propagation both ways implies key columns and join indexes on both sides may load for queries needing one direction | Single-direction relationships + `CROSSFILTER` scoped to the one measure that needs it |
| Binary / GUID / complex Delta types; `NaN`; mismatched relationship types; non-unique one-side | HARD | Documented unsupported types; *"Queries fail if duplicate values are detected in a one-side column"* — and web modeling does **not** validate cardinality | Cast/clean upstream; integer surrogate keys for GUIDs; enforce uniqueness and type parity in the gold layer with a data-quality check |
| Auto date/time (`Sales[Date].[Year]`) | HARD on **SQL** flavor | Auto date/time is supported on OneLake, not supported on Direct Lake on SQL | Ship an explicit Date dimension table in the lakehouse and mark it as a date table |
| Model table partitions; user-defined aggregations; hybrid tables | HARD | Not supported on either flavor (*"however partitioning can be done at the Delta table level"*) | Partition the Delta table on a low-cardinality column; build real aggregate Delta tables + relationships |
| `DIVIDE(CALCULATE(SUM(Sales[Amt]),F), CALCULATE(SUM(Sales[Amt]),F)+1)` | SLOW-ANY | Repeated sub-expression | `VAR Amt = CALCULATE(SUM(Sales[Amt]), F) RETURN DIVIDE(Amt, Amt + 1)` |
| `SUMMARIZECOLUMNS` inside a measure | SLOW-ANY + wrong results | Does not honor surrounding filter context as authors expect; the most common generated-DAX bug | `CALCULATETABLE` + `SUMMARIZE`/`GROUPBY`, or an iterator over a low-cardinality grouping |

## Push-it-upstream decision framework

Direct Lake *"depends on data preparation being done in the data lake"* — Spark
jobs, T-SQL DML, dataflows, pipelines — *"which helps ensure that data
preparation logic is performed upstream in the architecture to maximize
reusability."* Treat upstream as a first-class destination, not a fallback.

**Decision checklist — run in order, stop at the first match.**

1. Does the result depend on the **user's filter selection** (time-intelligence-
   to-date, ranking, share-of-total)? → **Measure. Do not materialize.**
   Materializing these creates a combinatorial explosion of columns.
2. Is it a **ratio or average**? → **Measure**, over materialized **numerator and
   denominator** columns. Never materialize the ratio.
3. Is the row-level math **additive/distributive** (`SUM(a) ± SUM(b)`, not
   `SUM(a*b)`)? → **Measure** over existing columns. Cheapest option: no storage,
   no refresh cost, 2 column loads.
4. Is it **row-level and non-additive** (`SUMX(a*b*c)`), or **string derivation**,
   or a would-be **calculated column**? → **Materialize upstream.** Go to 6.
5. Is it an aggregate repeatedly evaluated at a fixed high grain (per order,
   per customer-month)? → **Aggregate Delta table at that grain + relationship.**
   User-defined aggregations are not supported, so it must be a real table.
6. **Where upstream?**

| Situation | Destination |
|---|---|
| Deterministic, >1 consumer, stable schema | Gold-layer Delta column (Spark / T-SQL / Dataflow Gen2), V-Order enabled. **Default answer.** |
| One model only, cheap to express in SQL | SQL view **materialized** as a Delta table, or a lakehouse materialized view. Never a plain non-materialized view — that is a fallback trigger |
| Author has no lakehouse write access | Import-mode table in a composite model — **Direct Lake on OneLake only**; Import supports Power Query data prep |
| Would be high-cardinality with no reuse | **Do not materialize.** You would trade an FE cost for a permanent transcoding cost on every cold query touching it |
| Would push the model past the on-disk size guardrail (F2–F32 cap at 10–40 GB) | Do not materialize; reduce or aggregate instead |

Criteria summary: push upstream when the result is **row-level**, **non-additive**,
**filter-context-independent**, **low-cardinality**, **reusable**, and only
changes when source data changes. Keep it in DAX when it must respond to user
selection, is additive, or touches only integer/low-cardinality columns.

## Reporting a rewrite

Always report, for old and new:

```
C (columns)  R (relationships)  H (high-card/string columns)
Cold ms (clearValues+full, then Clear Cache, single run)
Warm ms (Clear Cache only, data resident)
```

Plus: which of the two costs the rewrite moved (acquisition vs query plan), and
which claims are heuristic and still unmeasured. A rewrite that halves hot time
but doubles the column set is a **regression** for real users, who mostly hit
cold/semiwarm after each framing — and MS Learn notes a model *"might reload onto
another Fabric cluster node in cold state"* spontaneously, so cold is not a
corner case.

---

## The `planning/` folder

**Only write a document for a multi-measure pass**, or when the recommendation is to push a calculation upstream into the lakehouse — that's a decision affecting the data pipeline, so it needs a durable record naming the table, the transformation, and why DAX was the wrong place for it.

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
| `requirements-*.md` | the agreed KPI definitions the DAX must produce |
| `direct-lake-audit-*.md` | **read this first** — it establishes the Direct Lake flavor and known fallback causes |
| `data-discovery-*.md` | Delta table layout and column detail behind push-it-upstream decisions |

### Write your output here

```
planning/dax-optimization-<scope>.md
```

Create `planning/` in the project root if it doesn't exist. Slugify the name
part (lowercase, hyphens).

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous
version was preserved. These documents are a record of what was known when;
overwriting destroys that.

### Every document starts with this header

```markdown
> **Written by:** `direct-lake-dax-generator` · **Date:** <YYYY-MM-DD>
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
