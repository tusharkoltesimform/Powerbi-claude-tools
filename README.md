# Power BI Skills for Claude Code

This repo holds a set of **Claude Code skills** for working with Power BI. A "skill" is a
folder of instructions that teaches Claude how to do one specific job really well. Once a
skill is installed, you don't run any special command to use it — you just talk to Claude
in plain English, and Claude automatically picks the right skill for the job.

There are 10 skills here: 6 pulled from official/community sources covering the whole
lifecycle of building a Power BI report (gathering requirements → designing the data model
→ optimizing DAX → designing the look → building the actual pages/charts → cleaning up the
model afterwards), plus 4 we built ourselves to fill gaps around **Direct Lake**, **DAX
readability**, and **row-level security** that no existing skill covered.

---

## The 6 core skills

### 1. `pbi-requirements-gathering` — "Let's plan this Power BI project properly"

**What it does:** Runs a structured Q&A with you (or your client) before any building
starts. It asks about business goals, data sources, security, performance, and more — one
question at a time — and flags risks as they come up. At the end it hands you a saved
markdown file (so you can resume later) and a clean summary you can share with a client.

**When to use it:** At the very start of a new Power BI project, or when scoping work for
a client/stakeholder.

**Example prompt:**
> "I'm starting a new Power BI project for our sales team. Can you run a requirements
> gathering session with me?"

---

### 2. `powerbi-modeling` — "Build me a solid data model"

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

### 3. `power-bi-dax-optimization` — "Make this DAX formula faster and cleaner"

**What it does:** Takes a DAX formula you already have and rewrites it to be faster, more
readable, and safer (e.g. replacing `/` with `DIVIDE`, adding variables, avoiding slow
patterns). It also explains exactly what it changed and why.

**When to use it:** Whenever a report is running slowly, or a formula looks messy and hard
to maintain.

**Example prompt:**
> "Please optimize this DAX formula for better performance:
> `Sales Growth = ([Total Sales] - CALCULATE([Total Sales], PARALLELPERIOD('Date'[Date], -12, MONTH))) / CALCULATE([Total Sales], PARALLELPERIOD('Date'[Date], -12, MONTH))`"

---

### 4. `powerbi-report-design` — "What should this report look like?"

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

### 5. `powerbi-report-authoring` — "Actually build the pages and charts"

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

### 6. `pbip-dependency-analyzer` — "What can I safely delete or clean up?"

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

## The 4 skills we built ourselves

These don't exist anywhere else — we researched them from Microsoft Learn, SQLBI, and the
Fabric community, then wrote them from scratch, because no existing skill (official or
community) covered Direct Lake mechanics, DAX explanation, or an RLS-specific workflow in
enough depth.

### 7. `direct-lake-fallback-checker` — "Why is my Direct Lake model falling back / erroring?"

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

### 8. `direct-lake-dax-generator` — "Write this DAX so it actually performs well on Direct Lake"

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

### 9. `dax-explainer` — "What does this measure actually do?"

**What it does:** Takes a DAX measure — especially one you inherited and don't fully trust
— and explains it in plain English: a one-sentence business summary, a step-by-step
walkthrough of how it evaluates, and any hidden assumptions or gotchas it depends on (like
an unmarked date table, or a calculation group silently rewriting what it returns). This is
purely for understanding/documentation — it doesn't change or optimize anything.

**When to use it:** Whenever you inherit a model and hit a measure you don't understand, or
before refactoring something so you know what it currently means.

**Example prompt:**
> "What does this measure actually do? `YoY% = DIVIDE([Sales] - CALCULATE([Sales],
> SAMEPERIODLASTYEAR('Date'[Date])), CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])))`"
>
> "I inherited this model — can you document what each of these measures does?"

---

### 10. `rls-role-generator` — "Set up (or check) row-level security"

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

## How the skills work together (typical flow)

```
1. pbi-requirements-gathering   → figure out what's needed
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

---

## How to install these skills in your own project

These skills are installed using the [`skills` CLI](https://www.npmjs.com/package/skills),
which works with Claude Code, Antigravity, Gemini CLI, GitHub Copilot, and more.

Run these commands from the root of **your own project** (not this repo):

```bash
# Requirements gathering + dependency analyzer (from lukasreese/powerbi-claude-skills)
npx skills add https://github.com/lukasreese/powerbi-claude-skills --skill pbi-requirements-gathering
npx skills add https://github.com/lukasreese/powerbi-claude-skills --skill pbip-dependency-analyzer

# Data modeling + DAX optimization (from github/awesome-copilot)
npx skills add https://github.com/github/awesome-copilot --skill powerbi-modeling
npx skills add https://github.com/github/awesome-copilot --skill power-bi-dax-optimization

# Report design + report authoring (from microsoft/skills-for-fabric)
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-design
npx skills add https://github.com/microsoft/skills-for-fabric --skill powerbi-report-authoring

# Direct Lake, DAX explanation, and RLS — the 4 skills we built ourselves, pulled from THIS repo
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-fallback-checker
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill direct-lake-dax-generator
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill dax-explainer
npx skills add https://github.com/tusharkoltesimform/Powerbi-claude-tools --skill rls-role-generator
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
