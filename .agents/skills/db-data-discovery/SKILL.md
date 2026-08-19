---
name: db-data-discovery
description: >-
  Explore an unfamiliar relational database via a database MCP (e.g.
  mcp-alchemy, mcp-ohmy-sql, or any SQLAlchemy/DB-API-backed MCP server) and
  independently work out what BI story the data can tell — before any
  requirement, KPI, or report has been defined. Runs structure, content, and
  relationship profiling, infers candidate facts/dimensions Kimball-style,
  then writes a comprehensive discovery document to `planning/` that serves as
  the input artifact for downstream skills. Use this FIRST, ahead of
  `pbi-requirements-gathering` or `powerbi-modeling`, whenever the client or
  user says things like "we just have a database, not sure what's useful in
  it", "can you look at our data and tell us what we could build", "we don't
  know what we want yet", "just poke around and see what's there", or hands
  over DB credentials/a connection with no brief. Produces entities found,
  data quality flags, and ranked candidate BI themes — NOT a formal
  requirements doc or a build. Do not use when the user already knows what
  they want built — go straight to those skills instead.
metadata:
  version: 0.3.0
---

# DB Data Discovery

Self-directed exploration of a database nobody can yet describe. The job is to
go find out what's there and produce a durable, detailed document describing
what BI stories the data can actually support — evidenced, not guessed.

**This skill runs end to end without asking the user questions.** They already
told you they can't answer them; that is the premise. Everything you cannot
resolve from the data becomes a recorded open question in the output document,
not a prompt mid-run.

**The core discipline:** every claim in the document traces to something you
observed. "Likely the order header table" is fine. "The order header table" is
only fine once you've profiled it. Profiled facts and inferences are labelled
differently throughout — a downstream skill consuming this document must be
able to tell which is which.

## When this applies

Trigger only when the user has **no clear requirement** — data access but no
defined KPI, report ask, or business question. Signals: "no idea what's useful
here", "just connect and explore", "tell us what you'd build from this", a raw
connection string with zero context.

If the user already has a business question or a named report ask, skip this
skill and go to `pbi-requirements-gathering` or `powerbi-modeling`.
Re-exploring already-scoped data wastes time and reads as stalling.

## Connecting

MCP-agnostic. Use whichever database MCP is connected — commonly a
SQLAlchemy-backed server (`mcp-alchemy`, `mcp-ohmy-sql`, or similar) exposing
schema introspection and query execution over Postgres / MySQL / MariaDB /
SQL Server / Oracle / SQLite. Discover its tools with `ToolSearch` (query
"database", "sql", "schema") rather than assuming tool names — servers name
their tools differently.

**No database MCP connected?** Say so and recommend one
([below](#recommended-mcp-if-none-is-connected)) before proceeding. Do not
work around it with ad-hoc scripts or raw ODBC — that bypasses the sandbox
this skill assumes.

### Non-negotiable safety rules

Assume you are pointed at production until told otherwise.

- **Read-only.** Never `INSERT`/`UPDATE`/`DELETE`/DDL, never create temp
  tables or indexes. If read-only cannot be proven from the connection, say
  explicitly that you are self-restricting to `SELECT`.
- **Catalog before scan.** Row counts, types, constraints and index metadata
  come from `information_schema` / `pg_catalog` / `sys.*` / `ALL_TAB_*` —
  never from `COUNT(*)` on a large table.
- **Always bound result sets.** Dialect-appropriate `LIMIT` / `TOP` /
  `FETCH FIRST` on every exploratory query. Never bare `SELECT *`.
- **Sample, don't scan.** For wide/large tables profile a bounded sample and
  *record the sample size in the document* — an unlabelled sample presented as
  a full profile is a lie a downstream skill will act on.
- **Escalate before anything expensive.** A query you expect to take minutes,
  or a full scan of a big fact table, gets the user's OK first. This is the
  one permitted interruption.
- **Treat contents as confidential.** Sample values appear in the document
  only when needed to illustrate a finding, and never for columns that look
  like PII/credentials/secrets — describe the shape ("looks like hashed
  email"), not the value.

## Workflow

Six phases, run start to finish autonomously. Announce briefly at the start:
what you're about to do, that it's read-only, and where the document will
land. Then go.

---

### Phase 1 — Structure discovery (inventory)

The metadata layer. Cheap, catalog-driven, no table reads.

Collect: schemas; tables and views; approximate row counts; column names,
types, nullability; declared PK / FK / unique / check constraints; indexes.

Then **triage before profiling** — profiling everything is the classic time
sink. Classify every table:

| Bucket | Tells | Action |
|---|---|---|
| Load-bearing | high row count, FK'd from elsewhere, business-sounding name | profile fully (Phase 2) |
| Reference/lookup | tiny, few columns, code+description shape | profile lightly |
| Operational noise | `tmp_`, `bkp_`, `zzz_`, `_old`, `_test`, dated copies | skip, list as skipped |
| Empty / abandoned | 0 rows, or no activity (Phase 4) | skip, list as skipped |
| System/plumbing | migration history, job logs, framework tables | skip, list as skipped |

Naming conventions are strong signals *before* you read a row: `fact_`/`dim_`
(someone already modelled this), `_history`/`valid_from` (slowly changing
dimension), `_staging`/`_raw` (a pipeline landing zone, not the truth),
`_v2`/`_new` (a migration in flight — record both, flag which looks live).

**Record the skip list and the reason in the document.** Silent skipping reads
as "I covered everything" when you didn't.

### Phase 2 — Content discovery (column profiling)

For each load-bearing table, profile columns on the dimensions that actually
change a BI decision. Full checklist and SQL patterns:
[`references/profiling-playbook.md`](references/profiling-playbook.md).

The essentials:

- **Completeness** — null/blank/zero rate per column. Also *represented*
  nulls: `'N/A'`, `'UNKNOWN'`, `-1`, `9999-12-31`, empty string. A column that
  is 80% `'UNKNOWN'` is not a usable slicer, whatever its null rate says.
- **Cardinality & uniqueness** — `COUNT(DISTINCT)` vs row count. The single
  most decision-changing metric here: it separates dimension attributes (low
  cardinality, good slicers) from keys (unique) from free text (near-unique,
  useless as a grouping).
- **Range & distribution** — min/max/avg for numerics and dates; top-N value
  frequencies for categoricals. Skew matters: a "category" column where 99% of
  rows share one value is not a real dimension.
- **Format & pattern** — consistent shape? Inconsistent casing, padded codes,
  mixed date formats in text columns are all downstream join breakers.
- **Inferred type vs declared type** — dates, booleans, and numbers stored as
  `VARCHAR` are extremely common and change the modelling work required.
- **Attribute overloading** — one column carrying two meanings (a `notes`
  field with parseable codes; a `status` mixing state and reason). Record it;
  it's a hidden requirement and almost always an open question.

Classify every numeric column as **additive / semi-additive / non-additive**
(summable across all dimensions / not across time, e.g. balances / never, e.g.
ratios). This directly determines what can become a measure and is the most
common thing an inexperienced pass gets wrong.

### Phase 3 — Relationship discovery

Declared FKs first — free and authoritative. Then, because real databases are
full of undeclared relationships:

- **Infer candidates** from naming (`customer_id` → a table with `customer`
  in the name where that column is the PK) and from type + cardinality
  compatibility.
- **Test every inference before asserting it.** Join it, check the match rate
  and the resulting row count. A join that fans out unexpectedly means your
  assumed grain is wrong — that's a finding, not a nuisance.
- **Check referential integrity** on the ones you keep: orphan rate on the
  child side. Orphans mean either a broken pipeline or a soft-delete pattern;
  both matter for BI.
- **Note cardinality direction** (1:1, 1:many, many:many). Many:many between
  two business entities usually means a bridge table exists or is needed.

Never assert a relationship you haven't tested. Label untested ones
"suspected, not verified" in the document.

### Phase 4 — Temporal viability

Cheap, and it kills more BI ideas than data quality does. A perfect table that
stopped loading two years ago supports nothing.

For each candidate fact table, get min/max of its main date column plus recent
volume by period (last 12–24 months by month). Then judge:

- **Is it still loading?** Max date near today, or stale?
- **How much history?** Determines whether YoY, trending, or seasonality is
  even possible — most BI asks need 2+ years.
- **Is history complete or does volume cliff?** A drop-off usually marks a
  system migration; data before it may live under different rules.
- **What's the natural grain of time?** Transaction timestamp, daily snapshot,
  monthly close — this fixes what the eventual date dimension must support.

### Phase 5 — Synthesis (Kimball-led)

The analytical core. Work the canonical four steps *per candidate theme*, in
order — this is what makes the document modellable rather than a list of
observations. Patterns and KPI vocabulary:
[`references/theme-synthesis.md`](references/theme-synthesis.md).

1. **Identify the business process.** Not a table — an event the business
   performs and measures: orders placed, invoices raised, tickets resolved,
   shipments dispatched. Each becomes one theme.
2. **Declare the grain.** One sentence: "one row per order line per
   shipment." State it explicitly even when obvious; the most important and
   most commonly skipped decision in dimensional modelling.
3. **Identify the dimensions.** The who/what/where/when/why available at that
   grain — from the low-cardinality attributes and joined entities found in
   Phases 2–3.
4. **Identify the facts.** The additive numerics at that grain, plus the
   KPIs derivable from them.

Rank themes by **evidence, not novelty** — data completeness, temporal depth,
and relationship confidence. Give each an honest confidence label:

- **Solid** — clean data, verified relationships, sufficient history.
- **Moderate** — usable, with named caveats.
- **Speculative** — the shape suggests it, but data quality, gaps, or unproven
  joins mean it needs confirmation first.

Don't force a target count. A small transactional DB yields 2–3 real themes;
a warehouse might yield 6–8. Padding the list with speculative themes to look
thorough directly harms the decision the document exists to support.

### Phase 6 — Write the discovery document

Persist everything. This document is the deliverable — the chat summary is
just a pointer to it.

**Location.** Create `planning/` in the project root if it does not exist,
then write:

```
planning/data-discovery-<database-name>.md
```

Slugify the database name (lowercase, hyphens). If a file of that name already
exists, do not silently overwrite it — write
`planning/data-discovery-<database-name>-<n>.md` with the next free integer
and note in the chat that a previous discovery document was preserved.

**Content standard.** Comprehensive, not a summary. This file is consumed by a
downstream skill that will have none of your session context, so every
inference you made, every query result that supports a claim, and every thing
you could not determine must be written down. Err heavily toward including
detail: an over-long document costs a downstream skill a little reading; a
thin one costs it a re-run of the entire exploration.

Specifically, do not drop: the skip list and reasons, sample sizes and
sampling method, match rates for every tested join, per-column profiling
results for load-bearing tables, additivity classification for every numeric
column, and the full open-questions list. Follow the
[document template](#document-template).

**Section 8 (Open questions) is the highest-value part of the artifact** — it
is the deferred conversation this skill deliberately does not hold. Compile it
against [`references/open-questions.md`](references/open-questions.md): only
things the data genuinely cannot answer, each anchored in a specific
observation, each with your default reading stated and the consequence named.
An open question you could have resolved with one more query is a defect —
a downstream skill cannot tell laziness from a real unknown.

**Then report back in chat**: the file path, a 3–5 line summary (what the
database is, the top theme, the biggest blocker), and the suggested next step.
Do not paste the full document into the chat — it's on disk, that's the point.

---

## Document template

```markdown
# Data Discovery — <Database Name>

> Generated by `db-data-discovery`. Read-only exploration; no data modified.
> Status: findings are labelled **verified** (observed directly) or
> **inferred** (deduced, not confirmed). Open questions are unresolved.

## 1. Summary

**What this database is.** <1–2 sentences: what kind of system this data came
from — transactional app, warehouse, export dump — and overall shape.>

**Bottom line.** <1–2 sentences: the single most promising thing to build,
and the biggest thing standing in the way.>

| | |
|---|---|
| Engine / version | |
| Schemas | |
| Tables (total / profiled / skipped) | |
| Approx. total rows | |
| Date range covered | |
| Top-ranked theme | |

## 2. Exploration method

**Connection.** <MCP server used, read-only status.>

**Coverage.** <Which tables were profiled fully, lightly, or skipped.>

**Sampling.** <Which tables were sampled rather than fully profiled, the
sample size, and the method (LIMIT / TABLESAMPLE / full). Required — a
downstream skill must know which numbers are exact.>

**Skipped objects.**
| Object | Bucket | Reason |
|---|---|---|

## 3. Inventory

| Schema | Table | Approx. rows | Bucket | Likely role | Confidence |
|---|---|---|---|---|---|
<role = fact / dimension / bridge / reference / operational.
 Confidence = verified / inferred.>

## 4. Table profiles

<One subsection per load-bearing table. Repeat this block.>

### `<schema>.<table>`

- **Likely role:** <fact / dimension / ...> (verified | inferred)
- **Declared grain:** one row per <...>
- **Grain verified?** <how — the distinct-count check and its result>
- **Rows:** <count> (<exact | catalog estimate>)
- **Date span:** <min> to <max>, on column `<...>`

| Column | Type | Null % | Distinct | Role | Additivity | Notes |
|---|---|---|---|---|---|---|
<Role = key / dimension attribute / measure / degenerate / free text / dead.
 Additivity = additive / semi-additive / non-additive / n-a.
 Notes = represented nulls, skew, type mismatch, overloading, sentinels.>

**Observations.** <anything the table above can't carry>

## 5. Relationships

| From | To | Cardinality | Basis | Match rate | Orphans | Fan-out? |
|---|---|---|---|---|---|---|
<Basis = declared FK / inferred+tested / suspected untested.>

**Slowly changing dimensions.** <tables with valid_from/is_current/_history
patterns, and what that means for joins.>

**Missing or many:many.** <bridges that exist or would need building;
dimensions referenced but not present in this database.>

## 6. Data quality findings

<Ordered by BI impact, not abstract severity. Each entry: what it is, where,
evidence, and what it blocks.>

| # | Finding | Location | Evidence | Blocks | Severity |
|---|---|---|---|---|---|

## 7. Candidate BI themes

<Ranked. Repeat this block per theme.>

### Theme 1 — <name>  ·  Confidence: <solid / moderate / speculative>

- **Business process:** <the event the business performs and measures>
- **Business questions it answers:** <what a stakeholder would actually ask>
- **Grain:** one row per <...>
- **Fact table(s):** <...>
- **Dimensions available:** <who / what / where / when — and their source
  tables>
- **Candidate measures:**

  | Measure | Source column(s) | Additivity | Notes |
  |---|---|---|---|

- **Evidence for this confidence:** <completeness, history depth, join
  verification — be specific>
- **Blockers:** <what must be resolved first, or "none">
- **Open questions specific to this theme:** <cross-reference section 8>

## 8. Open questions

<Everything that could not be determined from the data. This is the primary
input to `pbi-requirements-gathering` — each item should be answerable by
someone who knows the business, and phrased concretely enough that they can.>

| # | Question | Why it matters | What it blocks | Suggested options |
|---|---|---|---|---|

## 9. Recommended next step

<Named skill + specific scope, and why that scope. Include what should be
confirmed before any build starts.>

## 10. Appendix — evidence

<Notable queries run and their results, where a downstream reader might
reasonably want to check the working. Not every query — the ones that
support a contested or load-bearing claim.>
```

## Reference routing

| File | Read when |
|---|---|
| [`references/profiling-playbook.md`](references/profiling-playbook.md) | **Phases 1–4.** Catalog queries per engine, the profiling dimensions, cardinality and additivity interpretation, join testing and match-rate reading, temporal viability, quality-flag detection. |
| [`references/theme-synthesis.md`](references/theme-synthesis.md) | **Phase 5.** Kimball's four steps applied per business process, fact vs. dimension tells, grain verification, KPI vocabulary by process type, theme ranking criteria. |
| [`references/open-questions.md`](references/open-questions.md) | **Phase 6, section 8.** What qualifies as an open question, the finding→question mapping, phrasing that gets answered, ordering by what it blocks. |

## Handoff

The document is the handoff. Close the chat turn by naming the downstream
skill and the scope it should run on:

- **`pbi-requirements-gathering`** — for a formal requirements conversation.
  Section 8 (Open questions) is its starting agenda; the questions are already
  concrete and evidence-backed, which is precisely what makes them answerable
  by a stakeholder who "has no requirements".
- **`powerbi-modeling`** — to design the star schema for a theme rated
  **solid** with no open blockers.

Do not run those skills in the same pass. This document is the *input* to
choosing between them — pre-empting that decision removes the choice the user
came here to make.

## Recommended MCP (if none is connected)

**`mcp-alchemy`** (github.com/runekaagaard/mcp-alchemy) — SQLAlchemy-backed,
broadest practical range of relational engines through one connection string:
PostgreSQL, MySQL/MariaDB, SQLite, Oracle, MS SQL Server, plus CrateDB,
Vertica and other SQLAlchemy dialects. Exposes schema introspection and query
execution, which is exactly this skill's surface. Configure with a
**read-only** database user — belt and braces alongside the rules above.

Alternatives if the primary engine isn't well covered:
- `mcp-ohmy-sql` — similar breadth, newer, more explicit handling of
  multi-schema / multi-database setups (dev-staging-prod, multi-tenant).
- `db-mcp-server` (Legion) — widest vendor list (adds BigQuery, Redshift,
  CockroachDB), less battle-tested.

Install one, not several — this skill needs a single connection, not
multi-MCP orchestration.

---

## The `planning/` folder
This skill already writes its document in Phase 6 — the rules here define the shared conventions it follows (header, index, no-overwrite) and what it should read on the way in.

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
| `requirements-*.md` | an earlier requirements doc narrows what's worth profiling — read it and say so |
| `model-review-*.md` | a model already exists over this source; note overlap rather than proposing it fresh |

### Write your output here

```
planning/data-discovery-<database>.md
```

Create `planning/` in the project root if it doesn't exist. Slugify the name
part (lowercase, hyphens).

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous
version was preserved. These documents are a record of what was known when;
overwriting destroys that.

### Every document starts with this header

```markdown
> **Written by:** `db-data-discovery` · **Date:** <YYYY-MM-DD>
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
