---
name: direct-lake-fallback-checker
description: >-
  Diagnose why a Fabric/Power BI Direct Lake semantic model falls back to
  DirectQuery (Direct Lake on SQL) or hard-errors (Direct Lake on OneLake).
  Detects the Direct Lake flavor first, then audits TMDL/model metadata, pasted
  DMV output, or a live connection for fallback causes, capacity guardrail
  breaches, and unsupported objects, and maps each finding to a fix. Triggers:
  "why is my Direct Lake model slow", "check for DirectQuery fallback", "is my
  semantic model falling back", "Direct Lake guardrails", "DirectLakeBehavior",
  "fallback reason", "TABLETRAITS", "DirectLakeFallbackInfo", "Direct Lake
  refresh failed with warning", "too many parquet files / row groups", "Direct
  Lake on OneLake vs SQL", "audit my Direct Lake model before production".
  Not for DAX performance rewriting, report authoring, or general star-schema
  modeling.
metadata:
  version: 0.1.0
---

# Direct Lake Fallback Checker

Design-time audit of a Direct Lake semantic model for the conditions that cause
DirectQuery fallback (Direct Lake on SQL) or hard errors / failed refresh
(Direct Lake on OneLake). Produces a severity-ranked finding list with a fix per
finding.

## Scope

**Does:** flavor detection; fallback-cause detection from TMDL/TMSL, DMV output,
Delta Analyzer output, or a live XMLA/MCP connection; SKU guardrail comparison;
unsupported-object detection; remediation mapping; distinguishing real fallback
from cold-cache slowness.

**Does NOT:** rewrite or tune DAX (use `direct-lake-dax-generator`); build or
edit reports (`powerbi-report-authoring`); general model/star-schema design
(`powerbi-modeling`); run Spark `OPTIMIZE`/`VACUUM` for the user (recommend only).

## Topic routing

| File | Read when |
|---|---|
| [`references/fallback-causes.md`](references/fallback-causes.md) | Full 34-row cause catalogue, per-flavor symptoms, query-evaluation order, TMDL grep table |
| [`references/guardrails.md`](references/guardrails.md) | Per-SKU limits, other hard numeric limits, breach messages, how to measure current usage |
| [`references/diagnostics.md`](references/diagnostics.md) | `TABLETRAITS()`, DMVs, `FallbackReason` enum, Profiler events, Performance Analyzer, Log Analytics/KQL, `sempy_labs` calls, `DirectLakeBehavior` setters |
| [`references/remediation.md`](references/remediation.md) | Fix detail per cause |

## Workflow

### Step 1 — Detect the Direct Lake flavor (do this FIRST)

The entire diagnosis branches here. Do not report any fallback finding before
this is settled.

Gate first: is it Direct Lake at all? Require partitions with `mode: directLake`
and `compatibilityLevel` >= 1604. If neither, stop — this skill does not apply.

Then grep the **shared M expression** (the model-level `expression` object):

| Grep hit in shared expression | Flavor | Consequence |
|---|---|---|
| `AzureStorage.DataLake` | **Direct Lake on OneLake** | **No fallback exists.** Runs exclusively in `DirectLakeOnly`. Every defect below becomes a hard error or a failed refresh. `DirectLakeBehavior` is not applicable. |
| `Sql.Database` or `OneLake.SqlAnalytics(` | **Direct Lake on SQL** | Fallback exists, governed by `DirectLakeBehavior`. Defects degrade silently by default. |

If a live connection is available, `sempy_labs.directlake.get_direct_lake_sources()`
and `get_shared_expression()` return the same information.

If the flavor cannot be determined (no shared expression available, only DMV
output pasted), say so and report findings under both branches rather than
guessing.

### Step 2 — Read the fallback setting (Direct Lake on SQL only)

Grep the `model` object case-insensitively for `directLakeBehavior`.

- **Absent => `Automatic`** => silent fallback is live in production. Flag it.
- `DirectLakeOnly` => defects surface as errors. Good for dev.
- `DirectQueryOnly` => always DirectQuery; the model is not benefiting from
  Direct Lake at all.

Note the meta-cost argument even on clean models (verbatim, MS query-performance
doc): *"fallback relies on hybrid query plans to support both DirectQuery and
VertiScan with some tradeoffs on performance even when Direct Lake doesn't need
to fallback. If possible, disable DirectQuery fallback to avoid hybrid query
plans."*

TMDL casing of the property value is unconfirmed — grep case-insensitively and
do not bake an exact-string match. See `references/diagnostics.md` for the TMSL,
TOM, and Python setters.

### Step 3 — Choose the evidence source available

In descending order of confidence:

1. **Live connection** (XMLA / Power BI Modeling MCP / Fabric notebook) — run
   `EVALUATE TABLETRAITS()` and the DMVs in `references/diagnostics.md`.
2. **Pasted DMV / `TABLETRAITS()` / Delta Analyzer output** — interpret against
   the `FallbackReason` enum and the SKU guardrail table.
3. **TMDL/TMSL metadata only** — run the metadata greps (Step 4). This catches
   unsupported objects and design defects but **cannot** see SQL-endpoint RLS /
   DDM / OLS / CLS, guardrail breaches, or framing state. Say which checks you
   could not perform.

### Step 4 — Metadata audit

Run the grep checks in `references/fallback-causes.md` (§ TMDL greps). At
minimum: calculated columns, calculated tables (with the exemptions in
Step 6), view-backed partitions, duplicate `entityName`, relationship data-type
mismatches, bidirectional relationships, `binary`/GUID column types, hierarchies
on Direct Lake tables, auto date/time tables, mixed partition modes, `role`
blocks, `refreshPolicy`/`alternateOf`, and whether the SQL endpoint is
referenced by GUID.

### Step 5 — Guardrail check

Get the workspace SKU (`sempy_labs.directlake.get_sku_size()`), then compare
each table's Delta stats (`sempy_labs.delta_analyzer(<table>)`) against
`references/guardrails.md`. Compare Parquet files, row groups, and row count per
table, plus total size against the disk/OneLake limit (finite only on F2–F32).

Docs are self-contradictory on scope: one page says *"The Max model size on
disk/OneLake guardrail is evaluated at the model level and affects all queries.
All other guardrails presented in the table are evaluated per query"*, another
says *"A single table that exceeds any guardrail limit prevents Direct Lake mode
for the entire model."* State both when reporting; do not silently pick one.
Practical reading: table limits are checked per query against the tables that
query touches.

### Step 6 — Apply the false-positive guards

See below. Prune findings before reporting.

### Step 7 — Report

Per finding: cause, evidence (file/line, DMV row, or measured number vs limit),
symptom **for the detected flavor**, severity, fix (from
`references/remediation.md`). Severity ordering:

1. Hard errors / refresh failures in the detected flavor.
2. Silent fallback (DL/SQL, `Automatic`) — highest business risk because nobody
   is being told.
3. Unsupported objects that block deployment.
4. Performance-only issues (memory pressure, cold cache, tiny row groups,
   V-Order off).

Recommend `DirectLakeBehavior = DirectLakeOnly` in dev to surface everything,
and Direct Lake on OneLake for new models (no fallback, no hybrid plans).

## Cause summary — silent fallback vs hard error

Full catalogue with detection detail: `references/fallback-causes.md`.

| Cause | DL on SQL (`Automatic`) | DL on SQL (`DirectLakeOnly`) | DL on OneLake |
|---|---|---|---|
| SQL endpoint RLS on a referenced table | SILENT fallback | Error | Query error (SQL RLS not applied over OneLake) |
| SQL endpoint DDM | SILENT fallback | Error | n/a |
| SQL endpoint OLS | Docs conflict: fallback (enum 5 + fix table) **or** error (security doc). Report both. | Error | Error |
| SQL endpoint CLS on a queried column | **HARD error** | Error | n/a |
| Semantic model OLS on a queried object | **HARD error** (by design, all modes) | Error | Error |
| Table over an unmaterialized SQL view | SILENT fallback | Error | **Not supported at all** |
| Parquet files / row groups / rows per table over guardrail | SILENT fallback; refresh succeeds **with warning** | Error | **Refresh FAILS**, model unqueryable |
| Max model size on disk/OneLake exceeded | SILENT fallback | Error | Refresh fails |
| Table not framed (created via TOM/TMSL, never refreshed) | SILENT fallback | Error | Error on unprocessed tables |
| Delta table missing (schema drift / dropped) | SILENT fallback | Error | Error |
| Transient load error | SILENT fallback | Query fails | Query fails |
| Memory pressure, columns can't page in | SILENT fallback | Query fails | Query fails / heavy paging |
| Lakehouse OneLake security + SQL endpoint switched to SSO/delegated | **SILENT fallback 100% of the time** | Everything fails | n/a |
| Calculated columns on DL tables | Not supported (metadata/refresh error, not fallback) | same | Not supported |
| Calculated tables referencing DL objects | Not supported | same | **Supported (preview)** |
| Composite model mixing DL with DirectQuery/Dual | Not supported | same | Supported (Import via web modeling; DQ/Dual via XMLA) |
| Auto date/time | Not supported | same | Supported |
| Binary / GUID / complex Delta types; `NaN`; strings > 32,764 chars | Not supported (both flavors) | same | Not supported |
| Relationship data-type mismatch | Invalid model / error | same | same |
| Duplicate values on the one-side | **Queries FAIL** (web modeling does no validation) | same | same |
| Hybrid tables, model partitions, user-defined aggregations | Not supported | same | Not supported |
| Gateway for refresh; cross-region; My Workspace; SP profiles | Not supported | same | Not supported |
| Two model tables from the same source table | Edit tables / refresh error | same | same |
| Bidirectional relationships when the source uses OneLake security RLS | n/a | n/a | **Not supported** |
| Semantic model (DAX) RLS | Supported — **no fallback** | Supported | Supported |

## False-positive guards

Do **not** flag these:

- **Calculation groups, field parameters, what-if parameters.** Explicitly
  supported in all Direct Lake scenarios even though they implicitly create
  calculated tables. Exempt `calculationGroup` tables, tables carrying the
  `ParameterMetadata` extended property, and the what-if `_Values` pattern from
  any "calculated table" rule.
- **Semantic model RLS (DAX roles).** Supported, does not cause fallback. Only
  *SQL-endpoint* RLS does. (Do recommend pairing model RLS with a fixed-identity
  cloud connection.)
- **Calculated tables on Direct Lake on OneLake.** Supported in preview — only a
  defect on DL/SQL.
- **Composite models and auto date/time on Direct Lake on OneLake.** Supported
  there; only unsupported on DL/SQL.
- **`DirectQuery_Begin` / `DirectQuery_End` trace events alone.** MS docs
  verbatim: *"the presence of EngineEdition queries and possibly queries to
  check Object-Level Security (OLS) do not represent a fallback because the
  engine always uses DirectQuery mode for these non-query processing related
  checks."* Filter those statements out before concluding fallback.
- **Excel PivotTables / "Analyze in Excel".** The claim that MDX clients force
  fallback is **unverified** — do not state it. What is documented: MDX clients
  carry DirectQuery-like feature limitations (session-scoped MDX such as named
  sets, calculated members, and default members unsupported; query-scoped `WITH`
  supported) and user-defined hierarchies on Direct Lake tables are not
  supported. Report that as a functionality limitation, not fallback.
- **Slowness with no fallback evidence.** Cold/semiwarm cache and framing look
  like fallback but are not. Use the table below.
- **`DatasetMode` in `SemanticModelLogs`.** Documented values are Import,
  DirectQuery, Composite — there is no documented "DirectLake" value, so its
  absence proves nothing.

### Cold cache / framing vs real fallback

| Signal | Cold cache / transcoding | Real DirectQuery fallback |
|---|---|---|
| Profiler | `VertiPaq_SE_Query_*` events present, `VertiPaq_SE_Query_Cache_Miss` | `DirectQuery_Begin`/`_End` around storage-engine work (after filtering EngineEdition/OLS checks) |
| Performance Analyzer | No "Direct query" row; long "Other"/query time | **"Direct query"** metric row present |
| `TABLETRAITS()` | `DirectLakeFallbackInfo` = `None` | non-`None` reason |
| `INFO.STORAGETABLECOLUMNSEGMENTS()` | segments exist but `IsResident` = false | not informative |
| Re-run the same query | 2nd run much faster (warm/hot) | 2nd run still slow (DQ every time) |
| Data recency | Frozen at last framing | Always latest data |

Also check whether automatic updates are suspended: Power BI suspends the
"Keep your Direct Lake data up to date" (AutoSync) framing after a
non-recoverable refresh error and resumes only after a successful on-demand
refresh. A model that looks "not framed" is often here.

---

## The `planning/` folder
An audit is a point-in-time record used to decide whether to ship. Write it down with the date and the model state it reflects, so a later re-run can be compared against it.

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
| `requirements-*.md` | tells you the performance and refresh targets the audit should be judged against |
| `model-review-*.md` | prior structural findings; don't re-report them as new |
| `dax-optimization-*.md` | a measure may already have been flagged or rewritten |

### Write your output here

```
planning/direct-lake-audit-<model>.md
```

Create `planning/` in the project root if it doesn't exist. Slugify the name
part (lowercase, hyphens).

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous
version was preserved. These documents are a record of what was known when;
overwriting destroys that.

### Every document starts with this header

```markdown
> **Written by:** `direct-lake-fallback-checker` · **Date:** <YYYY-MM-DD>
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
