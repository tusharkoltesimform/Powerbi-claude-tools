# Compiling the Open Questions

Section 8 of the discovery document. This is the single highest-value part of
the artifact for downstream consumers, and the easiest to write badly.

This skill never asks the user anything mid-run — it records what it could not
determine instead. That constraint is what makes this section load-bearing:
it *is* the conversation, deferred and written down.

---

## What belongs here

Only things that **cannot be resolved from the data**. If another query would
answer it, run the query — an open question that you were simply too lazy to
investigate is a defect in the document, and a downstream skill has no way to
tell the difference.

The legitimate categories:

| Category | Example |
|---|---|
| **Semantic meaning** | what a cryptic code, status, or flag actually denotes |
| **Which source is authoritative** | two near-identical tables, one presumably legacy |
| **Business rule behind a pattern** | why 12% of rows carry a particular status |
| **Modelling intent** | point-in-time vs. current value for an SCD dimension |
| **Which measure is "the" measure** | order date vs. invoice date vs. ship date |
| **Whether a quality issue is known** | accepted, being fixed, or news to them |
| **Scope beyond this database** | data the fact references that isn't here |
| **Priority** | which theme maps to a live business pain |

---

## The mapping from findings to questions

Mechanical. Every open question should trace to a specific Phase 2–5 finding.

| Finding | Question it generates |
|---|---|
| Two plausible readings of a table/column | "Is X A or B?" — with your reading stated as the default |
| A cryptic code with meaningful volume | "`status = 'CX'` is 12% of rows — what does it denote?" |
| Two near-identical tables | "Is `dim_cust_v2` live and `dim_cust` legacy?" |
| An SCD dimension | "For historical reporting: the customer's region *at order time*, or their region today?" |
| A quality flag | "Is this known and accepted, being fixed, or news?" |
| Multiple date columns on a fact | "Should sales be measured by order date or invoice date?" |
| Negative/zero amounts | "Are negative amounts returns, corrections, or errors?" |
| Attribute overloading | "`status` mixes states and reasons — is that deliberate?" |
| Orphaned FK rows | "Are orphans expected (soft deletes) or a broken load?" |
| A missing expected dimension | "There's no cost data — does it live in another system?" |
| Volume cliff | "Volume drops 80% before 2022 — was there a migration?" |
| Ranked themes | "Which of these is closest to a live business pain?" |

---

## How to phrase them

The whole point is that these get answered by someone who told you they have
**no requirements**. They cannot tell you what to measure. They can absolutely
tell you what `CX` means. Phrase accordingly.

**Anchor every question in an observation.** Include the evidence inline — the
table, the column, the percentage. A question that reads like a generic
requirements-gathering prompt will get a shrug; one that quotes a real number
from their own database gets a real answer.

**State your reading as the default.** "I've read `dim_cust_v2` as the live
customer table and `dim_cust` as legacy — is that right, or the reverse?"
Confirming or correcting a stated position is far easier than answering an
open question, and it means silence still leaves the document usable.

**Offer options where the answer space is small.** Two or three concrete
choices beats an open prompt.

**Say what it blocks.** Every question needs a stated consequence, or it gets
triaged to the bottom and never answered. "Blocks: all revenue measures" earns
attention that "would be good to know" does not.

Compare:

| Weak | Strong |
|---|---|
| "What are your KPIs?" | "`orders.amount` and `orders.net_amount` differ on 34% of rows — which is revenue?" |
| "Tell me about data quality." | "18% of `orders.customer_id` values have no match in `customer` — expected soft deletes, or a broken load?" |
| "How do you define a customer?" | "`customer` has 1.2M rows but only 340k appear in `orders` — are the rest prospects, or a merge of several sources?" |

---

## Table format

Use the document's section 8 columns, and fill all of them:

| # | Question | Why it matters | What it blocks | Suggested options |
|---|---|---|---|---|

- **Why it matters** — the business or modelling consequence, not a restatement.
- **What it blocks** — name the specific theme, measure, or dimension. This is
  what lets a downstream skill triage.
- **Suggested options** — your default reading first, where one exists.

---

## Ordering

By what they block, descending:

1. Blocks the top-ranked theme entirely
2. Blocks a specific measure or dimension within a viable theme
3. Changes confidence or scope but blocks nothing
4. Nice to know

A downstream skill working top-down should hit the questions that unblock the
most valuable work first. If the list runs long, that ordering is the only
thing making it usable.

---

## Cross-referencing

Each theme in section 7 lists the open-question numbers specific to it, and
each question names the theme it blocks. The redundancy is deliberate — a
downstream skill may enter the document from either direction, and neither
path should dead-end.
