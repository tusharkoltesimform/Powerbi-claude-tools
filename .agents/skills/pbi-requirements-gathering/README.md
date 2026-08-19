# Power BI Requirements Gathering — Claude Skill

> Most Power BI projects don't fail during the build.  
> They fail in the first two weeks because nobody asked the right questions.

This Claude skill fixes that.

Built by a senior Power BI consultant. Based on real project failures.

---

## What it does

A structured, **evidence-first** requirements gathering assistant for Power BI projects.
Claude looks for what already exists — a live semantic model, a data discovery document, a
client brief — extracts everything it can from that, then asks only about what the evidence
cannot answer. One question at a time, across 10 phases, flagging risks as they surface, and
producing a portable requirements document your whole team can use.

For a small to mid-size project, the full conversation takes between **half an hour and two
hours**, depending on how quickly you can confirm answers. Large enterprise projects take
longer. **With good evidence in hand it is far shorter** — 6–10 sharp questions rather than
fifty generic ones.

---

## Intake modes (v1.2)

Before asking anything, the skill checks for evidence in this order:

| Order | Evidence found | Mode | Questions | Behaviour |
|-------|----------------|------|-----------|-----------|
| 1 | **Live Power BI semantic model** (via Power BI MCP) | **A** | 6–10 | Reads tables, measures, relationships, RLS roles. Asks about intent, correctness, and the delta. |
| 2 | **A data discovery document** (`planning/data-discovery-*.md`) | **B** | 8–12 | Data and modelling largely answered; that document's open-questions list becomes the agenda. |
| 3 | **Client brief / BRD / KPI sheet** | **C** | 6–12 | Extracts what is stated, gap-analyses the rest, asks about genuine gaps and ambiguities only. |
| 4 | **Nothing** | **D** | 12 + depth | Cold start: a 12-question rapid round to map the project, then deeper only where it matters. |

**Modes compose.** A live model *plus* a client brief is the standard brownfield engagement;
a model *plus* a discovery document is the strongest evidence position there is. All
applicable extractions run, then the union of the gaps is interviewed once — never as
separate conversations.

Full detail — the phase-coverage matrix, what to extract from a semantic model via MCP, the
12-question rapid round — is in [`references/intake-modes.md`](references/intake-modes.md).

### Two rules that make this work

**Evidence covers structure; it is blind to intent.** Phases 2, 3, 7 and 8 (data,
modelling, security, business logic) are largely readable from a model or a discovery
document. Phases 1, 6 and 10 — sponsorship, the decision being driven, visual requirements,
adoption — are readable from nothing, ever. Those get asked in every mode, including Mode A.

**What exists is not what is required.** An existing measure proves someone once wanted
something roughly like it — not that it is correct, used, or still wanted. Everything read
from a model is recorded as *"currently implemented"* until a stakeholder confirms it.
Without that distinction you faithfully re-implement the client's existing mistakes and call
it a requirements document.

### Provenance

Every captured answer is tagged with its source — `[model]`, `[discovery]`, `[document]`,
`[stakeholder]`, `[inferred]` — so a downstream skill can tell an observation of the existing
build from an agreed requirement. Where a document and a model conflict, the model wins on
what *is*, the document wins on what is *wanted*, and the conflict itself becomes a question.

---

## 10 Phases

| # | Phase | What it catches |
|---|-------|----------------|
| 1 | Business Context & Sponsorship | Vague scope, weak sponsor, missing decision makers |
| 2 | Data & Sources | Dirty data, missing ownership, access problems |
| 3 | Data Modelling & Semantic Layer | Flat tables, no star schema, missing naming conventions |
| 4 | Performance & Scale | Wrong storage mode, volume surprises, high cardinality |
| 5 | Admin & Infrastructure | Refresh limits, gateway issues, Fabric readiness |
| 6 | Report & Visual Requirements | Scope creep, KPI conflicts, mobile gaps |
| 7 | Security, Access & Licensing | RLS design, viewer count, licensing surprises |
| 8 | Integration & Business Logic | KPI definition conflicts, currency, fiscal year |
| 9 | Governance & Workspace Standards | Naming conventions, version control, dataset certification |
| 10 | Change Management & Adoption | No adoption plan, missing training, resistance not addressed |

---

## Outputs

**1. Portable Markdown file** — saved locally, paste back into any Claude session to resume,
update, or hand off. Includes a Quick Summary at the top: answered questions, red flags,
overall readiness score, and recommended next step. Also written to
`planning/requirements-<project>.md` so downstream skills can read it without a copy-paste.

**2. HTML Requirements Summary** — clean, client-ready output with a readiness score, phase
progress bars, collapsible phase sections, and a colour-coded risk register.

---

## How to use

### Option A — Cowork or Claude Code (recommended)

1. Install this skill (download `pbi-requirements-gathering.skill`, add via Settings → Skills)
2. Start a new conversation and say:  
   *"Start Power BI requirements gathering for [project name]"*
3. Claude detects what evidence is available, announces the mode, and begins
4. Answer one question at a time — Claude flags risks inline
5. Save the markdown file after each phase
6. Paste it back next session to resume

**To use Mode A**, have the semantic model open in Power BI Desktop (or reachable via XMLA)
with the Power BI MCP connected. **To use Mode B**, run `db-data-discovery` first, or point
Claude at an existing `planning/data-discovery-*.md`. **To use Mode C**, hand Claude the
brief at the start rather than after the interview begins.

### Option B — Manual

1. Copy `SKILL.md` contents into a Claude system prompt
2. Start a conversation as above

---

## Resuming a session

Paste your saved `requirements.md` at the start of any new Claude session:

*"Here are my requirements so far: [paste markdown]. Pick up where we left off."*

Claude reads your progress, preferences, and open flags — and continues from the right
phase. Evidence detection re-runs only if something may have changed since (a model has
since been built, discovery has since run).

---

## File structure

```
pbi-requirements-gathering/
├── SKILL.md                          # Claude skill instructions
├── pbi-requirements-gathering.skill  # One-click install bundle
└── references/
    ├── intake-modes.md               # Mode detection, phase coverage, model extraction,
    │                                 #   the 12-question rapid round
    ├── questions.md                  # Full question bank with red flags + tips
    └── requirements-template.md      # Portable markdown template with Quick Summary
```

---

## Related skills

- [`db-data-discovery`](../db-data-discovery/) — run *before* this skill when the client has
  no idea what's in their data. Produces the Mode B input document.
- [`dax-explainer`](../dax-explainer/) — in Mode A, hand it any gnarly existing measure
  rather than guessing at the business rule encoded in the DAX.
- [`powerbi-modeling`](../powerbi-modeling/) — consumes the requirements document to design
  the model.
- [pbi-report-builder](https://github.com/lukasreese/powerbi-claude-skills) — Generate Power
  BI PBIR report files programmatically

---

## About

Framework built by **Lukas Reese** — Power BI consultant specialising in end-to-end
development, data modelling, and IBCS dashboard design.

- 🔗 [linkedin.com/in/lukasreese](https://linkedin.com/in/lukasreese)
- 🌐 [lukasreese.com](https://lukasreese.com)

The v1.2 evidence-first intake modes (`references/intake-modes.md`, Step 0, provenance
tagging, `planning/` output) were added in
[tusharkoltesimform/Powerbi-claude-tools](https://github.com/tusharkoltesimform/Powerbi-claude-tools).

---

*If this saved you time on a project, a ⭐ on the repo goes a long way.*
