# The `planning/` folder convention

Every skill in this repo that produces a **plan, report, analysis, or design**
— rather than directly changing a model or a report file — writes it into a
`planning/` folder in your project root, and reads what's already there before
starting.

That folder is the project's shared memory. It's the reason a skill can say
"I've read the discovery document, so I'll skip the data questions" instead of
starting from zero, and the reason you can come back three weeks later and find
out what was decided and why.

You don't need to create it or manage it. The skills do that.

---

## What lives there

```
planning/
├── INDEX.md                            one line per document — read this first
├── data-discovery-<database>.md         db-data-discovery
├── requirements-<project>.md            pbi-requirements-gathering
├── design-brief-<report>.md             powerbi-report-design
├── model-review-<model>.md              powerbi-modeling (review mode only)
├── rls-design-<model>.md                rls-role-generator
├── dax-optimization-<scope>.md          power-bi-dax-optimization
│                                        direct-lake-dax-generator
├── direct-lake-audit-<model>.md         direct-lake-fallback-checker
├── dependency-analysis-<project>.md     pbip-dependency-analyzer
└── measure-documentation-<model>.md     dax-explainer
```

---

## Which skills write, which only read

| Skill | Writes to `planning/` | When |
|---|---|---|
| `db-data-discovery` | ✅ always | its entire output is the document |
| `pbi-requirements-gathering` | ✅ always | the requirements document |
| `powerbi-report-design` | ✅ always | it touches no files; the design brief *is* the deliverable |
| `pbip-dependency-analyzer` | ✅ always | a deletion recommendation gets acted on later, often by someone else |
| `direct-lake-fallback-checker` | ✅ always | a dated audit you can re-run and compare against |
| `rls-role-generator` | ✅ design only | the design, DAX reasoning, test matrix, and leak audit — **TMDL role files still go to the model** |
| `power-bi-dax-optimization` | ⚠️ multi-measure only | a single rewrite stays in chat; an optimisation pass gets written up |
| `direct-lake-dax-generator` | ⚠️ multi-measure only | plus always when the recommendation is to push a calculation upstream |
| `dax-explainer` | ⚠️ bulk only | "what does this do?" stays in chat; documenting a model gets written up |
| `powerbi-modeling` | ⚠️ review mode only | the model is normally the deliverable; proposals and reviews get documented |
| `powerbi-report-authoring` | ❌ never | the PBIR files are the deliverable — it only *reads* the design brief |

The rule behind the table: **if the output is a decision or a finding rather
than a built artifact, it goes in a file.** Advice that exists only in a chat
transcript is lost the moment the session ends.

---

## The rules every skill follows

### Read before starting

1. List `planning/`. Missing folder means no prior context — carry on.
2. Read `INDEX.md` if present.
3. Read the documents relevant to the task at hand.
4. Say in one line what was found and used. If a document exists and was
   deliberately ignored, say why.

### Respect what the documents say about themselves

Documents label findings **verified** vs. **inferred**, record **sample sizes**,
and list **open questions**. A skill reading them must not promote an inference
to a fact, or treat an open question as answered, just because it's written down.

### Observation beats documentation

If a document describes a model, database, or report that no longer matches what
the skill can actually observe, **the observation wins** — and the discrepancy
gets reported, because it means either the document is stale or something
changed unexpectedly.

### Never overwrite

An existing filename means the new document is written as `-2`, `-3`, and the
skill says the previous version was preserved. These files are a record of what
was known when; overwriting destroys that.

### Every document carries a provenance header

```markdown
> **Written by:** `db-data-discovery` · **Date:** 2026-08-19
> **Based on:** salesdb via mcp-alchemy (read-only), sampled where noted
> **Status:** draft
> **Related:** planning/requirements-sales-performance.md
```

Without it you can't tell how much to trust the contents or whether something
newer has replaced it.

### The index gets updated

```markdown
# Planning Index

| Date | Document | Written by | Status | Summary |
|------|----------|------------|--------|---------|
| 2026-08-19 | data-discovery-erpdb.md | db-data-discovery | draft | 3 themes; Sales Performance solid, Returns speculative |
| 2026-08-19 | requirements-sales-performance.md | pbi-requirements-gathering | reviewed with user | Mode B; 9 questions; 2 red flags on data ownership |
```

### You're told before and after — never silently

**Before writing**, the skill says so and names the path. If it's one of the
conditional writers, it also says why this warrants a document rather than an
inline answer.

**After writing**, you get the path, a 3–5 line summary, what else changed (the
index line, a preserved prior version), and the suggested next step.

You never get the whole document pasted back into chat — writing it to disk was
the point. And a skill never writes silently: a file you don't know about is
worse than no file, because you'd re-ask for the work and a later skill would
find a document nobody had reviewed and treat it as agreed.

---

## What this looks like in practice

```
You:  "Here's the connection string for the client's ERP database. They want
       'some dashboards' but can't tell us what."

      db-data-discovery explores it read-only
      → writes planning/data-discovery-erpdb.md
      → appends a line to planning/INDEX.md

You:  "Let's go with sales performance. Gather requirements."

      pbi-requirements-gathering reads INDEX.md, finds the discovery doc,
      reads it, announces Mode B
      → "I've read the discovery document, so I'll skip the data and modelling
         questions. 9 questions, mostly business context."
      → writes planning/requirements-sales-performance.md

You:  "Design an executive dashboard for this."

      powerbi-report-design reads the requirements doc for audience and KPIs
      → writes planning/design-brief-exec-dashboard.md

You:  "Build it."

      powerbi-report-authoring reads the design brief as its build contract
      → writes PBIR files. Adds nothing to planning/.
```

Each step picks up where the last left off, and you can read any of it yourself
at any point.

---

## Using it yourself

It's just markdown in your project. Read it, edit it, commit it, send it to a
client.

Worth knowing:

- **Commit `planning/` to source control.** The decision history is as valuable
  as the code, and it's how a teammate picks up your project.
- **`INDEX.md` is the fastest way in.** Start there rather than opening files at
  random.
- **Check the `Status` line** before trusting a document. `draft` means it hasn't
  been through a human yet.
- **Edit freely.** If you correct a document, skills reading it later will use
  your correction. If you mark one `superseded by planning/x.md`, they'll follow
  the pointer.
- **Open questions are yours to answer.** `db-data-discovery` in particular
  deliberately never interrupts you and records everything it couldn't determine
  as a question instead. Answering them in the file, or in conversation, is what
  turns a speculative theme into a buildable one.
