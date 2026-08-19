# Power BI Skills for Claude Code

This repo holds a set of **Claude Code skills** for working with Power BI. A "skill" is a
folder of instructions that teaches Claude how to do one specific job really well. Once a
skill is installed, you don't run any special command to use it — you just talk to Claude
in plain English, and Claude automatically picks the right skill for the job.

There are **11 skills** here: 6 pulled from official/community sources covering the whole
lifecycle of building a Power BI report (gathering requirements → designing the data model
→ optimizing DAX → designing the look → building the actual pages/charts → cleaning up the
model afterwards), plus 5 we built ourselves to fill gaps around **exploratory data
discovery**, **Direct Lake**, **DAX readability**, and **row-level security** that no
existing skill covered.

The skills below are listed **in the order you'd normally use them**, from "we have a
database and no idea what to do with it" through to "the project is mature and needs a
clean-up". Each one is tagged 🟦 **core** (from an official/community source) or 🟩 **ours**
(built in this repo).

---

## Quick reference — the whole lifecycle

| # | Skill | Use it when | Source |
|---|-------|-------------|--------|
| 1 | [`db-data-discovery`](#1-db-data-discovery--) | You have a database but nobody knows what BI to build from it | 🟩 ours |
| 2 | [`pbi-requirements-gathering`](#2-pbi-requirements-gathering--) | Scoping a project before any building starts | 🟦 core |
| 3 | [`powerbi-modeling`](#3-powerbi-modeling--) | Building tables, relationships, measures | 🟦 core |
| 4 | [`rls-role-generator`](#4-rls-role-generator--) | The model needs row-level security | 🟩 ours |
| 5 | [`power-bi-dax-optimization`](#5-power-bi-dax-optimization--) | A DAX formula is slow or messy (Import / DirectQuery) | 🟦 core |
| 6 | [`direct-lake-dax-generator`](#6-direct-lake-dax-generator--) | Writing or tuning DAX on a Fabric Direct Lake model | 🟩 ours |
| 7 | [`direct-lake-fallback-checker`](#7-direct-lake-fallback-checker--) | Before shipping a Direct Lake model to production | 🟩 ours |
| 8 | [`powerbi-report-design`](#8-powerbi-report-design--) | Deciding what the report should look like | 🟦 core |
| 9 | [`powerbi-report-authoring`](#9-powerbi-report-authoring--) | Actually building the pages and charts | 🟦 core |
| 10 | [`pbip-dependency-analyzer`](#10-pbip-dependency-analyzer--) | Cleaning up an old or messy project | 🟦 core |
| 11 | [`dax-explainer`](#11-dax-explainer--) | Any time — you hit a measure you don't understand | 🟩 ours |

---

## 1. `db-data-discovery` 🟩

### "We have a database — tell us what we could build from it"

**What it does:** Connects to a relational database through a database MCP server and
explores it on its own, without you needing to know what you want first. It maps the
schemas and tables, profiles the columns (nulls, cardinality, value distributions, sentinel
values like `'UNKNOWN'` and `9999-12-31`), works out which tables are facts and which are
dimensions, tests the joins between them (including relationships nobody declared as
foreign keys), checks whether each table is still being loaded, and then proposes a ranked
shortlist of **candidate BI themes** — each with the business question it answers, the
grain, the dimensions available, and candidate KPIs.

It runs **read-only** and **end to end without asking you questions** — that's the whole
point, since it's designed for the case where you *can't* answer them yet. Anything it
can't work out from the data (what a cryptic status code means, which of two similar tables
is live) gets written down as an **open question** instead of interrupting you.

At the end it writes a detailed document to `planning/data-discovery-<database>.md`, which
skill #2 reads directly as its input.

**When to use it:** A client hands you database credentials and no brief. Nobody can say
what reports they want. You're doing a pre-sales assessment and need to know whether the
data can even support what's being discussed.

**Example prompt:**
> "Here's the connection to our sales database — we're not really sure what's useful in
> there. Can you explore it and tell us what we could build?"
>
> "Explore this database and write up what BI themes it could support."

> **Needs a database MCP server.** See [Database MCP setup](#2-database-mcp--for-db-data-discovery)
> below — `mcp-alchemy` is the recommended one and covers PostgreSQL, MySQL/MariaDB,
> SQL Server, Oracle, and SQLite through a single connection string.

---

## 2. `pbi-requirements-gathering` 🟦

### "Let's plan this Power BI project properly"

**What it does:** Runs a structured Q&A with you (or your client) before any building
starts. It asks about business goals, data sources, security, performance, and more — one
question at a time — and flags risks as they come up. At the end it hands you a saved
markdown file (so you can resume later) and a clean summary you can share with a client.

**We extended this one.** Instead of always starting from a blank sheet, it now looks for
evidence *first* and only interviews you about what the evidence can't answer — which means
far fewer questions and much sharper ones:

| It finds | Mode | What happens |
|---|---|---|
| A **live Power BI semantic model** (via the Power BI MCP) | A | Reads your existing tables, measures, relationships, and RLS roles, then asks ~6–10 questions about intent and what's wrong with the current model |
| A **`planning/data-discovery-*.md`** document from skill #1 | B | Data and modelling questions are already answered; asks ~8–12 about business context, starting from that document's open-questions list |
| A **client brief / BRD / KPI spreadsheet** you provide | C | Extracts what's stated, gap-analyses the rest, asks ~6–12 about genuine gaps and ambiguities only |
| **Nothing** | D | Falls back to a 12-question rapid round to map the project, then goes deeper only where it matters |

Modes combine — an existing model *plus* a brief is the normal brownfield case. Every
captured answer is tagged with where it came from (`[model]`, `[discovery]`, `[document]`,
`[stakeholder]`, `[inferred]`), and anything read out of an existing model is recorded as
*"currently implemented"* rather than *"required"* until someone confirms it — so you don't
accidentally re-build someone else's mistakes and call it a requirements document.

Output goes to `planning/requirements-<project>.md`.

**When to use it:** At the very start of a new Power BI project, or when scoping work for
a client/stakeholder.

**Example prompt:**
> "I'm starting a new Power BI project for our sales team. Can you run a requirements
> gathering session with me?"
>
> "Here's the discovery doc you wrote and a brief from the client — can you turn these into
> a requirements document?"
>
> "Our Power BI model is open in Desktop. Can you gather requirements for extending it?"

---

## 3. `powerbi-modeling` 🟦

### "Build me a solid data model"

**What it does:** Helps design and improve the actual Power BI data model — star schemas,
table relationships, DAX measures, row-level security (RLS), and naming conventions. It
connects to your live model (via the Power BI Modeling MCP tool) to check it against best
practices before suggesting changes.

**When to use it:** When you're setting up tables/relationships, writing measures, or want
someone to review your model for mistakes.

**Example prompt:**
> "Can you check my Power BI model and tell me if my Sales and Customer tables are set up
> as a proper star schema?"
>
> "Create a measure called Total Sales that sums the Amount column in the Sales table."

---

## 4. `rls-role-generator` 🟩

### "Set up (or check) row-level security"

**What it does:** Turns a plain-English access rule ("branch managers should only see their
own branch; regional managers should see their region plus every branch under it") into a
working Row-Level Security setup: the DAX filter expression, the security mapping table
design if you need one, the actual role file, and a test-user matrix so you can prove it
works before rolling it out. It also audits an existing model for the ways RLS actually
leaks data in practice — which, importantly, is never through a measure "bypassing" the
filter (that's a myth — DAX literally cannot see or remove a row filter), but through data
that gets read via a path RLS never reached in the first place, like a calculated table.

**When to use it:** Setting up RLS for the first time, translating a business access rule
into DAX, or auditing an existing model you're not fully confident is secure.

**Example prompt:**
> "Set up row-level security so branch managers only see their own branch's data, and
> regional managers see their region plus all branches under it."
>
> "Can you audit my model's RLS setup and tell me if there's any way data could leak?"

---

## 5. `power-bi-dax-optimization` 🟦

### "Make this DAX formula faster and cleaner"

**What it does:** Takes a DAX formula you already have and rewrites it to be faster, more
readable, and safer (e.g. replacing `/` with `DIVIDE`, adding variables, avoiding slow
patterns). It also explains exactly what it changed and why.

**When to use it:** Whenever a report is running slowly, or a formula looks messy and hard
to maintain. For **Import** and **DirectQuery** models — if you're on Fabric Direct Lake,
use skill #6 instead.

**Example prompt:**
> "Please optimize this DAX formula for better performance:
> `Sales Growth = ([Total Sales] - CALCULATE([Total Sales], PARALLELPERIOD('Date'[Date], -12, MONTH))) / CALCULATE([Total Sales], PARALLELPERIOD('Date'[Date], -12, MONTH))`"

---

## 6. `direct-lake-dax-generator` 🟩

### "Write this DAX so it actually performs well on Direct Lake"

**What it does:** Writes or rewrites DAX measures with Direct Lake's real cost model in
mind. Direct Lake isn't a different DAX *language* — it's the same engine as Import mode —
but every measure pays an extra cost for how many columns it touches, since each column is
loaded on demand from OneLake. This skill minimizes that column-touch cost, avoids patterns
that risk fallback (like proposing a calculated column), and — most importantly — knows when
a calculation shouldn't be DAX at all and should instead be pushed upstream into a
materialized Delta table column or a Spark/SQL transformation in the Lakehouse.

**When to use it:** Any time you're writing new DAX for a Direct Lake model, or an existing
Direct Lake measure feels slow and you want it rewritten properly instead of guessing.

**Example prompt:**
> "Write a DAX measure for total revenue by region — this model is on Direct Lake."
>
> "This measure is slow on our Direct Lake dataset, can you optimize it?"
>
> "Should this calculation be a DAX measure or should I push it upstream into the
> lakehouse?"

---

## 7. `direct-lake-fallback-checker` 🟩

### "Why is my Direct Lake model falling back / erroring?"

**What it does:** Audits a Fabric Direct Lake semantic model for the specific patterns that
cause it to silently fall back to DirectQuery (on Direct Lake **on SQL**) or hard-error (on
Direct Lake **on OneLake**) — before it hits production. It first figures out which of the
two Direct Lake "flavors" your model is on (that changes everything downstream), then checks
for calculated columns/tables, relationship cardinality issues, capacity guardrail breaches
(row counts, model size vs. your Fabric SKU), and unsupported objects — and tells you exactly
how to fix each one. It's also careful not to flag things that are actually fine (calculation
groups, field parameters, and what-if parameters are supported and shouldn't be flagged).

**When to use it:** Before shipping a Direct Lake model to production, or when a Direct Lake
report is mysteriously slow and you suspect it's silently querying the source instead of
using the in-memory cache.

**Example prompt:**
> "Check my semantic model for anything that would cause Direct Lake to fall back to
> DirectQuery."
>
> "Why is my Direct Lake report slow on first load — is this normal cold-cache behavior or
> is something actually falling back?"

---

## 8. `powerbi-report-design` 🟦

### "What should this report look like?"

**What it does:** This is the "art director" skill — it doesn't touch any files, it just
decides *what a report should look like and why*. It picks a tone (e.g. "executive",
"analytical"), a page layout style, chart types, colors, and fonts, based on who the report
is for. It hands off its decisions to `powerbi-report-authoring` to actually build.

**When to use it:** Before building a new report, or when a report looks "boring"/generic
and needs a redesign.

**Example prompt:**
> "I need a Power BI dashboard for our executive team to check company performance in
> under 10 seconds. Can you design what it should look like?"
>
> "This report looks bland — can you redesign it to look more professional?"

---

## 9. `powerbi-report-authoring` 🟦

### "Actually build the pages and charts"

**What it does:** This is the one that **builds real charts and pages** inside your Power
BI project (PBIP) files. You describe what you want in plain English, and it figures out
the correct fields from your data model, writes the report file correctly using Microsoft's
official tools, checks it for errors, and even reloads Power BI Desktop and takes a
screenshot to confirm it looks right — all before telling you it's done.

**When to use it:** Any time you want to add, edit, or fix a chart, page, KPI card, table,
slicer, filter, or theme in an actual Power BI report.

**Example prompt:**
> "Add a bar chart showing total sales by region on the Overview page."
>
> "Add 4 KPI cards at the top of the page for Total Sales, Total Orders, Profit, and
> Profit Margin."
>
> "Switch this report to a dark theme."

---

## 10. `pbip-dependency-analyzer` 🟦

### "What can I safely delete or clean up?"

**What it does:** Scans your whole Power BI project and maps out how everything connects —
which measures depend on which columns, which visuals use which measures, etc. It tells
you exactly what's unused and safe to delete, and what would break if you deleted a
specific thing.

**When to use it:** Before cleaning up an old/messy model, or whenever you're nervous about
deleting something and want to know what depends on it first.

**Example prompt:**
> "Analyze my Power BI model and tell me which measures and columns are unused and safe
> to delete."
>
> "What would break if I deleted the 'Total Cost' measure?"

---

## 11. `dax-explainer` 🟩

### "What does this measure actually do?"

**What it does:** Takes a DAX measure — especially one you inherited and don't fully trust
— and explains it in plain English: a one-sentence business summary, a step-by-step
walkthrough of how it evaluates, and any hidden assumptions or gotchas it depends on (like
an unmarked date table, or a calculation group silently rewriting what it returns). This is
purely for understanding/documentation — it doesn't change or optimize anything.

**When to use it:** Whenever you inherit a model and hit a measure you don't understand, or
before refactoring something so you know what it currently means. **Use this at any point in
the lifecycle** — it's listed last only because it isn't tied to a particular stage.

**Example prompt:**
> "What does this measure actually do? `YoY% = DIVIDE([Sales] - CALCULATE([Sales],
> SAMEPERIODLASTYEAR('Date'[Date])), CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])))`"
>
> "I inherited this model — can you document what each of these measures does?"

---

## How the skills work together (typical flow)

```
0. db-data-discovery            → explore the source database when nobody knows what they
                                   want yet; writes planning/data-discovery-*.md
1. pbi-requirements-gathering   → figure out what's needed (reads the discovery doc above,
                                   and/or your live model, and/or a client brief)
2. powerbi-modeling             → build the data model (tables, relationships, measures)
3. rls-role-generator           → set up row-level security, if the model needs it
4. power-bi-dax-optimization    → clean up/speed up any tricky DAX along the way
   (or direct-lake-dax-generator, if the model is on Fabric Direct Lake)
5. direct-lake-fallback-checker → sanity-check the model before shipping (Direct Lake only)
6. powerbi-report-design        → decide what the report should look like
7. powerbi-report-authoring     → actually build the pages/charts
8. pbip-dependency-analyzer     → clean up unused stuff once the project is mature
9. dax-explainer                → whenever you (or a teammate) inherit a measure you don't
                                   understand — use this any time, not just at the end
```

You don't have to use them in order or all of them — just describe what you need in plain
language, and Claude will use whichever skill fits.

### The `planning/` folder — the project's shared memory

**Every skill that produces a plan, report, analysis, or design writes it into a `planning/`
folder in your project — and reads what's already there before it starts.** Skills that
build things directly (the model, the report files) only read it.

That's what lets one skill say *"I've read the discovery document, so I'll skip the data
questions"* instead of starting from zero — and lets you come back weeks later and find out
what was decided and why.

```
planning/
├── INDEX.md                            ← one line per document; read this first
├── data-discovery-erpdb.md              ← db-data-discovery
├── requirements-sales-report.md         ← pbi-requirements-gathering
├── design-brief-exec-dashboard.md       ← powerbi-report-design
├── model-review-sales.md                ← powerbi-modeling (review mode)
├── rls-design-sales.md                  ← rls-role-generator (design; TMDL still goes to the model)
├── dax-optimization-sales-measures.md   ← power-bi-dax-optimization / direct-lake-dax-generator
├── direct-lake-audit-sales.md           ← direct-lake-fallback-checker
├── dependency-analysis-salesproj.md     ← pbip-dependency-analyzer
└── measure-documentation-sales.md       ← dax-explainer
```

The rules every skill follows:

- **Reads `INDEX.md` and the relevant documents first**, and says in one line what it found
  and used.
- **Never overwrites** — an existing name becomes `-2`, `-3`, and it tells you the previous
  version was kept. These files are a record of what was known when.
- **Every document carries a provenance header** — which skill wrote it, when, based on what
  evidence, and its status (`draft` / `reviewed with user` / `superseded by …`).
- **Respects labels in what it reads** — findings marked *inferred* don't get promoted to
  facts, and open questions don't get treated as answered.
- **Observation beats documentation** — if a document no longer matches the live model or
  database, what the skill can actually observe wins, and it reports the discrepancy.
- **Reports the path, not the document** — you get the file location and a short summary,
  not the whole thing pasted into chat.

You don't create or manage the folder; the skills do. It's plain markdown — read it, edit
it, commit it, send it to a client. Correcting a document means later skills use your
correction.

📄 **Full convention, including which skills write vs. only read: [`PLANNING.md`](PLANNING.md)**

### A worked example, end to end

```
You:    "Here's the connection string for the client's ERP database. They want 'some
         dashboards' but can't tell us what."

        → db-data-discovery explores it read-only and writes
          planning/data-discovery-erpdb.md, proposing 3 themes:
          Sales Performance (solid), Inventory Turns (moderate), Returns (speculative)

You:    "Let's go with sales performance. Gather requirements."

        → pbi-requirements-gathering reads that document, so it skips the data and
          modelling questions entirely and asks 9 questions about sponsorship, audience,
          KPI definitions, refresh, and licensing. Writes
          planning/requirements-sales-performance.md

You:    "Build the model."

        → powerbi-modeling designs the star schema from the requirements doc

You:    "Regional managers should only see their own region."

        → rls-role-generator writes the roles and a test-user matrix

You:    "Design and build an executive dashboard for this."

        → powerbi-report-design picks the tone, layout, and charts
        → powerbi-report-authoring builds the actual PBIP pages and screenshots them
```

---

## Requirements — what to install and configure

**Most of these skills need nothing beyond Claude Code.** They're instructions, not programs.
Six of the eleven work immediately on files already in your project. The rest need one
external piece each, listed below.

### Baseline

| | Needed for | Check |
|---|---|---|
| **Claude Code** | everything | `claude --version` |
| **Node.js 20+** | installing skills (`npx skills`), and the report-authoring CLIs | `node --version` |
| **Git** | installing skills from GitHub | `git --version` |

Node.js: `winget install OpenJS.NodeJS.LTS` (Windows) · `brew install node` (macOS) · distro
package or [nodesource](https://github.com/nodesource/distributions) (Linux).

### What each skill needs

| Skill | Requirement | Without it |
|---|---|---|
| 1. `db-data-discovery` | **database MCP** (`mcp-alchemy`) | can't run at all — it says so and stops |
| 2. `pbi-requirements-gathering` | Power BI MCP *(optional)* | works fine; loses Mode A (reading a live model), falls back to modes B/C/D |
| 3. `powerbi-modeling` | **Power BI Modeling MCP** | can't inspect or change a live model |
| 4. `rls-role-generator` | nothing required; MCP or TMDL files help | works from a described model; can't audit for leaks without seeing it |
| 5. `power-bi-dax-optimization` | nothing — paste the DAX | full function |
| 6. `direct-lake-dax-generator` | nothing required; Fabric access helps | can write DAX; can't verify against the real model |
| 7. `direct-lake-fallback-checker` | TMDL/DMV output, **or** XMLA/MCP connection | can still audit pasted DMV output or TMDL files |
| 8. `powerbi-report-design` | nothing — it writes a design brief | full function |
| 9. `powerbi-report-authoring` | **two CLIs** (below) + Power BI Desktop for screenshots | can't write or validate PBIR files |
| 10. `pbip-dependency-analyzer` | nothing — reads `.pbip`/TMDL files from disk | full function |
| 11. `dax-explainer` | nothing; TMDL files or MCP make it much better | explains the formula, but can't check hidden model influences |

**Fully self-contained** (5, 8, 10 — plus 4, 6, 11 in reduced form): paste DAX or point at
project files and go. **Everything else** needs one of the three setups below.

---

### 1. Power BI Modeling MCP

Needed by `powerbi-modeling`; unlocks Mode A in `pbi-requirements-gathering` and live-model
checks in `rls-role-generator`, `dax-explainer`, and `direct-lake-fallback-checker`.

Microsoft ships this as a **VS Code extension** (`analysis-services.powerbi-modeling-mcp`)
that bundles the server executable. Install the extension, then register the bundled
executable with Claude Code. A working Windows configuration looks like this:

```json
{
  "powerbi-mcp-server": {
    "type": "stdio",
    "command": "C:\\Users\\<you>\\.vscode\\extensions\\analysis-services.powerbi-modeling-mcp-0.4.0-win32-x64\\server\\powerbi-modeling-mcp.exe",
    "args": ["--start"],
    "env": {}
  }
}
```

Adjust the version and platform in the path to match what you installed. Add it with:

```bash
claude mcp add powerbi-mcp-server -- "<path-to>/powerbi-modeling-mcp.exe" --start
```

Then **open your model in Power BI Desktop** — the server connects to the running instance,
so nothing works until a model is actually loaded.

### 2. Database MCP — for `db-data-discovery`

The skill is MCP-agnostic and discovers whatever database tools are in your session.
**`mcp-alchemy`** is the recommended one: SQLAlchemy-backed, so a single connection string
covers PostgreSQL, MySQL/MariaDB, SQL Server, Oracle, SQLite, and other SQLAlchemy dialects.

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

> **Use a read-only database user.** The skill restricts itself to `SELECT`, uses catalog
> views instead of `COUNT(*)`, bounds every query, and escalates before anything expensive —
> but a read-only account is the guarantee that doesn't depend on the skill behaving.
> Alternatives if `mcp-alchemy` doesn't cover your engine: `mcp-ohmy-sql` (similar breadth,
> better multi-schema handling) or Legion's `db-mcp-server` (adds BigQuery, Redshift,
> CockroachDB). Install one, not several.

`uvx` comes with [uv](https://docs.astral.sh/uv/): `winget install astral-sh.uv` or
`curl -LsSf https://astral.sh/uv/install.sh | sh`.

### 3. Report-authoring CLIs — for `powerbi-report-authoring`

Two Microsoft CLIs, installed globally via npm:

```bash
npm install -g @microsoft/powerbi-report-authoring-cli@latest \
               @microsoft/powerbi-desktop-bridge-cli@latest
```

Confirm both are on `PATH`:

```bash
powerbi-report-author --version
powerbi-desktop --version
```

You also need **Power BI Desktop** installed, and your report saved in **PBIP format**
(File → Save As → `.pbip`, or enable *Power BI Project* under Preview features). The skill
edits PBIR files on disk and uses the desktop bridge to reload and screenshot the result —
without PBIP there are no files to edit.

### Optional extras

| | Adds | Install |
|---|---|---|
| **Microsoft Learn MCP** | current official docs for `powerbi-modeling` and the Direct Lake skills | `claude mcp add --transport http mslearn https://learn.microsoft.com/api/mcp` |
| **Fabric MCP** | Fabric workspace/lakehouse operations alongside the Direct Lake skills | `pip install ms-fabric-mcp-server`, then register the installed executable |
| **Tabular Editor** | round-tripping TMDL role files written by `rls-role-generator` | [tabulareditor.com](https://tabulareditor.com/) |
| **DAX Studio** | benchmarking the rewrites from the DAX skills | [daxstudio.org](https://daxstudio.org/) |

### Verify your setup

```bash
claude mcp list      # which MCP servers are connected
npx skills list      # which skills are installed in this project
```

If a skill needs something that isn't there, it tells you what's missing and what it can
still do without it — it won't fail silently or improvise a workaround.

---

## How to install these skills in your own project

These skills are installed using the [`skills` CLI](https://www.npmjs.com/package/skills),
which works with Claude Code, Antigravity, Gemini CLI, GitHub Copilot, and more.

Run these commands from the root of **your own project** (not this repo):

```bash
# --- 1. Data discovery (ours, from THIS repo) ---
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill db-data-discovery

# --- 2. Requirements gathering + dependency analyzer (from lukasreese/powerbi-claude-skills) ---
# NOTE: install pbi-requirements-gathering from THIS repo instead if you want our
# evidence-first version (modes A–D, planning/ output) — see below.
npx skills add https://github.com/lukasreese/powerbi-claude-skills --skill pbi-requirements-gathering
npx skills add https://github.com/lukasreese/powerbi-claude-skills --skill pbip-dependency-analyzer

# --- 3. Data modeling + DAX optimization (from github/awesome-copilot) ---
npx skills add https://github.com/github/awesome-copilot --skill powerbi-modeling
npx skills add https://github.com/github/awesome-copilot --skill power-bi-dax-optimization

# --- 4. Report design + report authoring (from microsoft/skills-for-fabric) ---
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-design
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-authoring

# --- 5. Direct Lake, DAX explanation, and RLS (ours, from THIS repo) ---
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-fallback-checker
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-dax-generator
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill dax-explainer
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill rls-role-generator
```

### Getting our extended `pbi-requirements-gathering`

The upstream version from `lukasreese/powerbi-claude-skills` always starts a fresh
interview. **Our version** (in this repo) adds the evidence-first intake modes described in
[skill #2](#2-pbi-requirements-gathering--) — reading a live semantic model, a discovery
document, or a client brief before asking anything, plus `planning/` output. To use ours,
install it from this repo instead of upstream:

```bash
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill pbi-requirements-gathering
```

Install one or the other, not both — they use the same skill name.

### Install everything in one go

```bash
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill db-data-discovery
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill pbi-requirements-gathering
npx skills add https://github.com/github/awesome-copilot --skill powerbi-modeling
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill rls-role-generator
npx skills add https://github.com/github/awesome-copilot --skill power-bi-dax-optimization
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-dax-generator
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-fallback-checker
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-design
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-authoring
npx skills add https://github.com/lukasreese/powerbi-claude-skills --skill pbip-dependency-analyzer
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill dax-explainer
```

Each command clones the source repo, pulls out just that one skill, and installs it into
`.agents/skills/<skill-name>` in your project (with a symlink set up for whichever AI tool
you're using, e.g. `.claude/skills/` for Claude Code).

**After installing:** just start chatting with Claude in plain English (see the example
prompts above) — no extra setup or commands needed. Claude reads the skill's trigger
phrases and loads the right one automatically.

**Tip:** Skills run with full agent permissions, so it's worth skimming a skill's
`SKILL.md` file before relying on it — especially ones from personal/unofficial GitHub
repos rather than official sources like Microsoft or GitHub.

### Checking or removing installed skills

```bash
# List all skills currently installed in the project
npx skills list

# Remove a skill
npx skills remove <skill-name>
```

---

## Contributing to this repo

The 5 skills we built live in `.agents/skills/`, with `.claude/skills/` symlinked to them
so Claude Code picks them up locally:

```
.agents/skills/
├── db-data-discovery/
│   ├── SKILL.md
│   └── references/{profiling-playbook,theme-synthesis,open-questions}.md
├── pbi-requirements-gathering/
│   ├── SKILL.md
│   └── references/{intake-modes,questions,requirements-template}.md
├── dax-explainer/
├── direct-lake-dax-generator/
├── direct-lake-fallback-checker/
└── rls-role-generator/
```

To add a skill: create the folder with a `SKILL.md` (frontmatter needs `name` and a
`description` that spells out its trigger phrases), symlink it into `.claude/skills/`, and
add an entry to `skills-lock.json`.

```bash
ln -s "$(pwd)/.agents/skills/<name>" .claude/skills/<name>
```
