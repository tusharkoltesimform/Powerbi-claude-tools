# DB Data Discovery — Claude Skill

> "We have a database. We're not really sure what we'd do with it."

This is the skill for the project that hasn't started yet — where the client has data access
but no brief, no KPIs, and no answer to "what do you want to build?"

It connects to the database, works it out itself, and writes down what it found.

---

## What it does

Self-directed, **read-only** exploration of a relational database through a database MCP
server. It runs **end to end without asking you questions** — that is the premise, since the
skill exists precisely for the case where nobody can answer them yet.

Six phases:

| Phase | What happens |
|-------|--------------|
| 1 | **Structure discovery** — schemas, tables, row counts, columns, constraints, indexes, all from catalog views. Then triage: load-bearing / reference / noise / empty / plumbing. |
| 2 | **Content discovery** — column profiling: null rates, *represented* nulls (`'UNKNOWN'`, `-1`, `9999-12-31`), cardinality, distributions, skew, format consistency, declared-vs-actual type, attribute overloading. Every numeric column classified additive / semi-additive / non-additive. |
| 3 | **Relationship discovery** — declared FKs first, then inferred joins *tested* for match rate, orphans, and fan-out. Untested inferences are labelled as such. |
| 4 | **Temporal viability** — is the table still loading? Enough history for YoY? Does volume cliff at a migration? What is the natural time grain? |
| 5 | **Synthesis** — Kimball's four steps per candidate theme: business process → grain → dimensions → facts. Themes ranked by evidence, each with an honest confidence label. |
| 6 | **Write the document** — everything persisted to `planning/data-discovery-<database>.md`. |

Output is a comprehensive document, not a chat summary — built to be read by a downstream
skill that has none of the session's context.

---

## What makes it useful

**It never asks you anything.** Everything it cannot determine from the data becomes a
recorded **open question** with your default reading stated, the consequence named, and the
evidence quoted — not an interruption mid-run. Those questions then become the opening agenda
for `pbi-requirements-gathering`.

**Every claim is labelled.** *Verified* (observed directly) vs. *inferred* (deduced,
unconfirmed). Sample sizes and sampling method are recorded wherever profiling was sampled
rather than complete. A downstream skill must be able to tell which numbers are exact.

**It won't pad the list.** Three solid themes beat eight where five are speculative — a long
list reads as thoroughness while actively degrading the decision it exists to support. If
only one theme is real, it says so, and says what would need to change for the others.

**Questions come out concrete.** "`orders.status = 'CX'` is 12% of rows — what does it mean?"
gets a real answer from a stakeholder who insists they have no requirements. "What are your
KPIs?" gets a shrug. That asymmetry is the entire reason exploration runs before the
conversation.

---

## Safety

Assumes production until told otherwise.

- **Read-only.** Never `INSERT`/`UPDATE`/`DELETE`/DDL, no temp tables, no indexes.
- **Catalog before scan.** Row counts from `information_schema`/`pg_class`/`sys.*`, never
  `COUNT(*)` on a large table.
- **Every query bounded** — dialect-appropriate `LIMIT`/`TOP`/`FETCH FIRST`. No bare
  `SELECT *`.
- **Sampling is disclosed**, with size and method, at the point of use.
- **Escalates before anything expensive** — a slow query or a full fact-table scan gets your
  OK first. The only permitted interruption.
- **Contents treated as confidential.** Sample values appear only to illustrate a finding,
  and never for anything shaped like PII, credentials, or secrets — it describes the shape,
  not the value.

Point it at a **read-only database user** anyway. That's the guarantee that doesn't depend on
the skill behaving.

---

## Setup

MCP-agnostic — it discovers whatever database tools are in your session. **`mcp-alchemy`** is
recommended: SQLAlchemy-backed, so one connection string covers PostgreSQL, MySQL/MariaDB,
SQL Server, Oracle, SQLite, and other SQLAlchemy dialects.

```bash
claude mcp add db \
  --env DB_URL="postgresql://readonly_user:password@host:5432/dbname" \
  -- uvx --from mcp-alchemy mcp-alchemy
```

| Engine | `DB_URL` |
|---|---|
| PostgreSQL | `postgresql://user:pass@host:5432/dbname` |
| MySQL / MariaDB | `mysql+pymysql://user:pass@host:3306/dbname` |
| SQL Server | `mssql+pymssql://user:pass@host:1433/dbname` |
| Oracle | `oracle+oracledb://user:pass@host:1521/?service_name=svc` |
| SQLite | `sqlite:///path/to/file.db` |

Alternatives: `mcp-ohmy-sql` (similar breadth, better multi-schema handling) or Legion's
`db-mcp-server` (adds BigQuery, Redshift, CockroachDB). Install one, not several.

Verify: `claude mcp list`

---

## How to use

```bash
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill db-data-discovery
```

Then just describe the situation:

> "Here's the connection to our sales database — we're not sure what's useful in there.
> Can you explore it and tell us what we could build?"

> "Explore this database and write up what BI themes it could support."

> "The client gave us DB access and no brief. Go see what's there."

**Don't use it** when you already know what you want built — go straight to
`pbi-requirements-gathering` or `powerbi-modeling`. Re-exploring scoped data wastes time and
reads as stalling.

---

## Output

`planning/data-discovery-<database>.md`, in 10 sections:

```
1.  Summary                  — what the database is, bottom line, key stats
2.  Exploration method       — connection, coverage, sampling caveats, skip list
3.  Inventory                — every table, bucket, likely role, confidence
4.  Table profiles           — per-column profiling for load-bearing tables
5.  Relationships            — basis, match rate, orphans, fan-out, SCD patterns
6.  Data quality findings    — what it is, where, evidence, what it blocks
7.  Candidate BI themes      — ranked, with grain, dimensions, measures, blockers
8.  Open questions           — the deferred conversation, ordered by what it blocks
9.  Recommended next step    — named skill + scope
10. Appendix — evidence      — the queries behind contested claims
```

Existing files are never overwritten — it writes `-2`, `-3` and tells you the previous
version was kept.

---

## File structure

```
db-data-discovery/
├── SKILL.md                          # Skill instructions, 6-phase workflow, doc template
└── references/
    ├── profiling-playbook.md         # Three levels of discovery, dialect SQL patterns,
    │                                 #   cardinality/additivity interpretation, join testing
    ├── theme-synthesis.md            # Kimball's four steps, fact/dimension tells,
    │                                 #   KPI vocabulary by process type, theme ranking
    └── open-questions.md             # What qualifies, finding→question mapping,
                                      #   phrasing that actually gets answered
```

---

## Related skills

- [`pbi-requirements-gathering`](../pbi-requirements-gathering/) — run *after* this. It reads
  the discovery document as its Mode B input, so the data and modelling questions are already
  answered and §8's open questions become the interview agenda.
- [`powerbi-modeling`](../powerbi-modeling/) — designs the star schema once a theme is chosen
  and confirmed.

---

## Method

Built from established data-profiling and dimensional-modelling practice rather than
invented structure:

- **Three levels of discovery** (structure → content → relationship) — the standard profiling
  decomposition, ordered cheapest-first so each level narrows the next.
- **Column profiling dimensions** — completeness, cardinality/uniqueness, range,
  distribution, pattern, inferred type, attribute overloading.
- **Kimball's four steps** — business process → grain → dimensions → facts, applied per
  business process rather than per table.
- **Grain declaration** as the decision everything else depends on, verified against the data
  rather than assumed.
- **Additivity classification** on every numeric column, which is what stops a `unit_price`
  column becoming a "total price" measure.
