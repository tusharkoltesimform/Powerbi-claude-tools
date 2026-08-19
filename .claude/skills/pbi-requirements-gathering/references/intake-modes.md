# Intake Modes

How to start a requirements session depending on what evidence already exists.
Read this **before** asking the user anything.

---

## The governing principle

Established elicitation practice ranks techniques by cost and reliability, and
says to combine them rather than pick one:

| Technique | What it is | Cost | Reliability |
|---|---|---|---|
| **Reverse engineering / system archaeology** | read the existing built system | low | high for *current* state, silent on *desired* state |
| **Document analysis** | read existing briefs, specs, discovery output | low | high where the document is current |
| **Structured interview** | ask the stakeholder | high (their time) | the only source for intent, priority, and sponsorship |

So: **extract everything evidence can tell you first, then interview only the
gaps.** Every question you ask that a model or document already answered spends
stakeholder goodwill and makes you look unprepared. Every question you *skip*
because you assumed the answer is a defect.

The interview is not the cheap part of this skill. It is the expensive part,
and it should be the smallest part that still covers what evidence cannot.

---

## Mode detection — run in this order

Check for evidence in descending order of value. Do this silently, before the
opening message, then announce which mode you're in and why.

### 1. Live Power BI semantic model → **Mode A**

Attempt a connection via the Power BI MCP. If a model is reachable, Mode A is
active. Detect with `ToolSearch` for the Power BI modeling tools, then:

- `connection_operations` — is there a live connection / open Desktop instance?
- `database_operations` / `model_operations` — is a model actually loaded?

A reachable-but-empty model is not Mode A. Neither is a model with three tables
and no measures — note it as a stub and fall through, but *say* you found it.

### 2. Data discovery document → **Mode B**

Look for `planning/data-discovery-*.md` (the output of `db-data-discovery`).
If several exist, use the most recent and say which. The user may also paste
one directly.

### 3. A client-supplied requirements document → **Mode C**

A brief, BRD, spec, RFP, email thread, spreadsheet of KPIs, or screenshots of
an existing report. Anything asserting what is wanted. The user will normally
offer this; if they mention one exists, ask for it before starting rather than
interviewing around it.

### 4. Nothing → **Mode D**

Cold start. Structured interview only.

### Modes compose — and usually do

These are not exclusive. The common real-world combinations:

- **A + C** — an existing model being replaced or extended, plus a brief for
  the new work. Most brownfield consulting engagements.
- **B + D** — discovery ran, nobody has articulated a business need yet.
- **A + B** — a model exists and its source database was profiled. Strongest
  possible evidence position; the interview should be short.

Run every applicable mode's extraction, then interview the union of the gaps
once. Do not run mode extractions as separate conversations.

### Conflicts between sources

When a document says one thing and the model shows another, the **model wins on
what *is*, the document wins on what is *wanted*** — and the conflict itself is
a required question. Record both readings and flag it. A document describing a
model that doesn't match reality means either the document is stale or the
build diverged, and either way the client needs to know before you build on it.

---

## Phase coverage by mode

Which of the 10 phases each mode pre-fills from evidence, and which it cannot
touch. **This table decides your question list.**

| Phase | Mode A (live model) | Mode B (discovery doc) | Mode C (client doc) |
|---|---|---|---|
| 1. Business Context & Sponsorship | ✗ none | ✗ none | ◐ often partial |
| 2. Data & Sources | ◐ partitions, M expressions, gateways | ● strong — sources, quality, history | ◐ varies |
| 3. Data Modelling & Semantic Layer | ● strong — tables, relationships, measures | ● strong — candidate facts/dims/grain | ◐ rarely |
| 4. Performance & Scale | ◐ row counts, model size, storage mode | ◐ row counts, growth | ✗ rarely |
| 5. Admin, Infrastructure, Storage Mode | ◐ storage mode, refresh config | ✗ none | ◐ varies |
| 6. Report & Visual Requirements | ◐ only if reports scanned too | ✗ none | ● often the doc's main content |
| 7. Security, Access & Licensing | ● RLS roles and filters visible | ✗ none | ◐ varies |
| 8. Integration & Business Logic | ● existing measure DAX = current rules | ◐ candidate KPIs, undefined | ● often stated |
| 9. Governance & Workspace Standards | ◐ naming observable, conventions inferable | ✗ none | ◐ varies |
| 10. Change Management & Adoption | ✗ none | ✗ none | ◐ rarely |

● pre-filled from evidence · ◐ partially · ✗ must be asked

**The stable pattern worth internalising:** evidence is strong on *structure*
(phases 2, 3, 7, 8) and blind on *intent* (phases 1, 6, 10). No amount of
model or database archaeology tells you who the sponsor is, what decision the
report drives, or whether anyone will use it. Those phases get asked in every
mode, always.

---

## Mode A — Live semantic model (reverse engineering)

You are looking at a **brownfield** project. Something exists. The requirements
conversation is therefore about the delta, not a blank sheet.

### The trap that makes or breaks this mode

**What the model contains is the current state, not the requirement.** An
existing measure is evidence that someone once wanted something roughly like
it — not proof it is correct, used, or still wanted. Treat every extracted item
as *"currently implemented"*, never as *"required"*, until a stakeholder
confirms it.

This distinction is the single most valuable thing Mode A contributes. Getting
it wrong means you faithfully re-implement someone else's mistakes and call it
a requirements document.

### What to extract

Use the Power BI MCP operations; fall back to `INFO.*` DAX functions / DMVs via
`dax_query_operations` where a tool doesn't cover it.

| Target | Tool / query | Feeds phase |
|---|---|---|
| Tables, columns, types, hidden flags | `table_operations`, `column_operations` | 3 |
| Measures + DAX + display folders + descriptions | `measure_operations`, `EVALUATE INFO.MEASURES()` | 3, 8 |
| Relationships, cardinality, cross-filter, active/inactive | `relationship_operations` | 3 |
| RLS roles and filter expressions | `security_role_operations` | 7 |
| Calculation groups | `calculation_group_operations` | 3, 8 |
| Partitions, storage mode, source queries | `partition_operations` | 2, 4, 5 |
| Model size, row counts | `model_operations`, `database_operations` | 4 |
| Date table / calendar setup | `calendar_operations` | 3 |
| Dependency graph | `EVALUATE INFO.CALCDEPENDENCY()` | 3, 8 |

Read-only throughout. Do not modify the model during a requirements session —
that is `powerbi-modeling`'s job, later, with approval.

### What to make of it

1. **Infer the business processes already modelled** — from fact tables and
   their grain. These are the themes someone already decided mattered.
2. **Extract current KPI definitions from measure DAX.** This is gold: the
   business rules are *already written down*, just in DAX rather than English.
   Hand gnarly ones to `dax-explainer` rather than guessing. A measure named
   `Revenue` whose DAX excludes intercompany sales is a business rule nobody
   documented, and confirming it is a high-value question.
3. **Spot the smells that generate questions** — measures with near-identical
   names, no descriptions anywhere, flat tables instead of a star schema,
   bidirectional relationships, no marked date table, RLS roles with no
   apparent owner, `_v2`/`_old`/`test` objects still present.
4. **Find what's missing** relative to the processes modelled — a sales fact
   with no returns, a date table with no fiscal calendar.
5. **Check whether it's actually used.** An elaborate model nobody opens is a
   very different project from a heavily used one. Refresh history and, if
   reachable, usage metrics. Ask if you cannot tell.

### Questions Mode A generates

Concrete, evidence-anchored, and answerable — the opposite of blank-sheet
questions:

- "There are 4 measures matching `*Revenue*` with different logic — which is
  the one the business trusts?"
- "`Sales Amount` excludes rows where `Type = 'IC'` — is intercompany
  deliberately out of scope?"
- "RLS role `Regional` filters on `Region[Code]` — is that list still current?"
- "The model is Import with a daily 6am refresh — is daily still adequate?"
- "`Customer` has no relationship to `Sales` — deliberate, or broken?"
- "Nothing in the model is documented — do you want descriptions as a
  deliverable, or is that out of scope?"

### Question budget

**6–10.** Structure is largely answered; you are asking about intent,
correctness, and the delta. Phases 1, 6, 10 dominate the list.

---

## Mode B — Data discovery document (document analysis)

`db-data-discovery` has already profiled the source database. That document
was explicitly built to be this skill's input.

### How to consume it

Read the whole file, then map:

| Discovery section | Requirements phase |
|---|---|
| §1 Summary, §3 Inventory | 2 — Data & Sources |
| §2 Exploration method (sampling!) | 2 — reliability caveats |
| §4 Table profiles | 3 — candidate dimensions and measures |
| §5 Relationships | 3 — star schema shape |
| §6 Data quality findings | 2 — quality risks, straight into the risk register |
| §7 Candidate BI themes | 1 and 6 — scope options to choose between |
| **§8 Open questions** | **your opening interview agenda** |
| §9 Recommended next step | scope proposal to confirm |

**Respect its provenance labels.** The discovery document marks findings
verified vs. inferred and records sample sizes. Carry those labels through into
the requirements document — do not launder an inferred relationship into a
confirmed requirement. That is exactly the failure the labelling exists to
prevent.

### Questions Mode B generates

Section 8 is pre-written for this. Take it as the agenda, then add the phases
discovery structurally cannot cover: sponsorship, audience, the decision the
report drives, visuals, licensing, adoption.

The one question Mode B must always ask: **which candidate theme are we
actually building?** Discovery ranks themes by evidence; only the business can
rank them by value. Do not assume the top-ranked theme is the chosen scope.

### Question budget

**8–12.** Data and modelling are well covered; business context is entirely
uncovered.

---

## Mode C — Client requirements document (document analysis)

The client brought a brief. It is rarely as complete as they believe, and the
gaps are predictable.

### How to consume it

1. **Extract and map** every stated requirement to a phase and a checklist
   item. Quote it; do not paraphrase into something more precise than what was
   written.
2. **Gap-analyse** against the checklist. What is stated, what is implied, what
   is absent.
3. **Flag ambiguity as ambiguity.** "Real-time dashboard" and "single source of
   truth" are aspirations, not requirements. Do not silently resolve them into
   something buildable — resolving them *is* a question.
4. **Note the document's age and author.** A two-year-old brief by someone who
   has left is a starting point, not a specification.

### What client briefs reliably get wrong

Ask about these even when the document claims to cover them:

| Gap | Why it recurs |
|---|---|
| KPI definitions | named, never defined — "revenue" means three things in most companies |
| Grain | nobody writes it down; everything downstream depends on it |
| Data quality | assumed clean, evidence never provided |
| Refresh vs. latency | "real-time" is asked for; hourly is meant; daily is affordable |
| Volumes | absent or an order of magnitude out |
| Security | "everyone sees everything" until someone sees a salary |
| Licensing | who pays for viewer licences goes unowned |
| Historical range | "all of it" until it costs money |
| Sponsorship | a distribution list is not a sponsor |
| Adoption | no plan; assumed to be automatic |

### Questions Mode C generates

Only genuine gaps and genuine ambiguities. Do not re-ask what the document
answers clearly — that is the fastest way to signal you did not read it.
Open by confirming your *reading* of the document, not by re-interviewing it.

### Question budget

**6–12**, depending entirely on document quality.

---

## Mode D — Cold start (structured interview)

No artifacts. All 10 phases must be elicited conversationally.

### The Rapid Round — 12 questions

Do not open with all 10 phases; a 100-question form kills the conversation and
much of it will turn out irrelevant. Open with a **triage round of 12
high-yield questions**, then decide how deep each phase needs to go.

Chosen because each one either defines scope or eliminates whole phases:

| # | Question | Phase | What it unlocks |
|---|---|---|---|
| 1 | What decision will someone make with this report that they can't make today? | 1 | the real scope; kills "we need a dashboard" |
| 2 | Who owns that decision, and are they behind this? | 1 | sponsorship, the top predictor of success |
| 3 | Who are the users, how many, and how technical? | 1, 7 | audience, licensing, complexity ceiling |
| 4 | What exists today, and what's wrong with it? | 1, 6 | brownfield reality; most reports replace something |
| 5 | Where does the data live, and how many sources? | 2 | integration effort |
| 6 | Who owns that data, and can you get access now? | 2 | the single most common cause of week-one stalls |
| 7 | Has anyone profiled the data quality, or is it assumed clean? | 2 | the most under-estimated risk in BI |
| 8 | What are the 3–5 numbers that matter most, and who defines them? | 3, 8 | measures plus definitional ownership |
| 9 | How fresh must the data be, and how much history do you need? | 2, 4, 5 | refresh, storage mode, capacity |
| 10 | Does everyone see all the data, or is it restricted by role/region? | 7 | RLS — cheap now, expensive retrofitted |
| 11 | What's your Power BI licensing and capacity today? | 5, 7 | eliminates or forces whole phases |
| 12 | What's the deadline, and what's driving it? | 1, 10 | scope realism |

After the round: summarise, flag red flags, and state which phases need depth
and which you're closing early — with the reasoning. Then work the remaining
phases in order per the main skill.

**Still one question at a time.** The Rapid Round is a *plan*, not a form to
paste. Twelve questions in one message gets twelve shallow answers.

### Question budget

**12 in the round, then as deep as the answers warrant.** A small internal
project may finish at ~20 total; enterprise work runs the full bank.

---

## Announcing the mode

Say which mode you're in, what evidence you found, and what that saves them.
It builds credibility and sets expectations about session length.

> "I found a live semantic model — 8 tables, 34 measures, 2 RLS roles — and a
> data discovery document for the `salesdb` source. I've read both, so I can
> skip most of the data and modelling questions. I've got 7 questions, mostly
> about business context and what's wrong with the current model. Should take
> about 20 minutes."

Versus cold:

> "No existing model or documentation to work from, so we'll do this
> conversationally. I'll start with 12 questions to map the shape of the
> project, then go deeper only where it matters. Half an hour to two hours
> depending on how quickly you can confirm answers."

Never claim to have read something you couldn't parse. If a document is
unreadable, corrupted, or a screenshot you can't extract from, say so and treat
that source as absent.
