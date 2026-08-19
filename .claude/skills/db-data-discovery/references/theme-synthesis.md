# Theme Synthesis

How to turn profiling results into candidate BI themes. Read during Phase 5,
and again when compiling the open-questions section of the discovery document.

The method is Kimball's four steps, applied *per business process* rather than
per table. Tables are what the source system needed; business processes are
what the business measures. The gap between those two is the whole job.

---

## Step 1 — Identify the business process

A theme is a **measurable event the business performs**, not a table. Orders
placed. Invoices raised. Tickets resolved. Shipments dispatched. Sessions
started. Payments collected.

Find them by looking for the fact-table tells from profiling:

| Tell | Why it points at a process |
|---|---|
| High row count, growing over time | events accumulate; entities don't |
| A date/timestamp column that spreads across the full range | each row is stamped when it happened |
| Several FK-shaped columns | the who/what/where/when of an event |
| Additive numeric columns | the measurements the event produced |
| Narrow and long rather than wide and short | the shape of a transaction log |

Contrast with the dimension tells: modest row count, descriptive text columns,
low-cardinality attributes, referenced *by* other tables rather than
referencing them, and dates that describe the entity (`created_at`,
`valid_from`) rather than an event.

Naming a process well matters more than it looks. "Orders" is a table.
"Order fulfilment" is a process that spans placement, picking, and dispatch —
and it tells you which tables belong to one theme.

### One process or several?

Split into separate themes when the events have **different grains** or
**different date stamps**. Order placement and order delivery are two
processes even when both live in the `orders` table — they're measured at
different moments and answer different questions. Combining them produces a
model where half the measures are wrong at any given date filter.

---

## Step 2 — Declare the grain

**One sentence, present tense, singular:** "One row per order line per
shipment." "One row per support ticket status change." "One row per account
per day."

State it explicitly even when it feels obvious. This is the most important
decision in dimensional modelling and the most commonly skipped one, and
getting it wrong invalidates every measure built on top.

Verify the declared grain against the data rather than assuming it:

```sql
SELECT COUNT(*) AS rows,
       COUNT(DISTINCT order_id) AS orders,
       COUNT(DISTINCT order_id || '-' || line_no) AS order_lines
FROM sales.order_lines;
```

If `rows` exceeds your candidate grain's distinct count, the grain is finer
than you thought — find the extra dimension. That extra thing is usually a
version, a snapshot date, or a source-system partition, and it is always worth
knowing about.

**Prefer the lowest grain the data supports.** Aggregates can be derived from
detail; detail cannot be recovered from aggregates. If the source only holds
pre-aggregated data, say so — it permanently caps what the BI layer can
answer, and the user needs that in writing before they commit.

---

## Step 3 — Identify the dimensions

The descriptive context available *at that grain* — who, what, where, when,
why, how.

Sources, in order of quality:

1. **Joined entity tables** — the FK-linked customer/product/location tables
   found in Phase 3. These are your real dimensions.
2. **Low-cardinality attributes on the fact itself** — status, channel, type,
   flag columns. Either roll up into an existing dimension or become small
   dimensions of their own.
3. **Degenerate dimensions** — high-cardinality identifiers with no attributes
   attached (order number, invoice number, transaction ref). They stay on the
   fact table; they are still useful for drill-through and count-distinct.
4. **Date** — every process needs one, and the profiling in Phase 4 already
   told you the required range and grain. Note *which* date column is the
   primary one when the fact has several (order date vs. ship date vs. invoice
   date) — that choice changes every time-based number.

Flag these dimension complications when profiling surfaced them:

- **Slowly changing** (`valid_from`/`is_current`/`_history`) — does the
  business want the value as it was at event time, or as it is today? This is
  a genuine business question and belongs in the open-questions list, not a modelling
  judgement call.
- **Role-playing** — one date dimension used as order date, ship date, and
  due date. Normal and fine; just name it.
- **Many:many** — needs a bridge. Say whether one exists in the data or has to
  be built.
- **Ragged hierarchies** — self-referencing parent/child (org charts, product
  categories, account trees). Buildable, but not trivially; flag the effort.
- **Missing dimension** — the fact references something not present in this
  database. That's a scope gap, and only the user can tell you where it lives.

---

## Step 4 — Identify the facts

The numeric measurements at that grain, plus what they compose into.

Every candidate measure carries its **additivity** (from the profiling
playbook), because that determines whether it can simply be summed:

- **Additive** — the backbone. Quantity, amount, cost, duration.
- **Semi-additive** — balances, inventory levels, headcount. Sum across
  everything except time; over time take the closing or average value.
- **Non-additive** — prices, rates, ratios, percentages, scores. Never sum
  them. Store the numerator and denominator as additive facts and compute the
  ratio at query time. A candidate KPI list that says "sum of unit price" is
  the clearest sign this step was skipped.

Also derivable without any stored numeric column at all: **counts of the fact
rows themselves** (order count, ticket count) and **distinct counts of a
degenerate dimension** (distinct customers ordering). Cheap, always available,
and often the KPI the business actually cares about.

### KPI vocabulary by process type

Use these as prompts, not a menu to paste. Pick only KPIs the profiled data
genuinely supports, and name the columns each one needs.

| Process type | Typical KPIs | Watch for |
|---|---|---|
| **Sales / orders** | revenue, units, order count, AOV, distinct customers, discount %, return rate | AOV and discount % are non-additive ratios |
| **Finance / AR-AP** | balance, aging buckets, DSO, collections, write-offs | balances are semi-additive |
| **Inventory** | on-hand, turns, stockout days, days of supply | on-hand is semi-additive; snapshots not events |
| **Service / support** | ticket volume, first-response time, resolution time, SLA %, backlog, reopen rate | backlog is semi-additive; durations often non-additive means |
| **Marketing** | sessions, conversions, conversion %, CAC, campaign spend/response | attribution is a business rule, not a data fact |
| **Operations / logistics** | throughput, cycle time, on-time %, defect rate, utilisation | percentages need explicit numerator/denominator |
| **HR / workforce** | headcount, hires, leavers, attrition %, tenure | headcount is semi-additive; attrition needs a defined window |
| **Subscription / SaaS** | MRR, churn %, retention, LTV, active accounts | requires SCD-aware customer state; frequently unsupported by raw data |
| **Web / product usage** | active users, events, funnel steps, retention cohorts | DAU/MAU are distinct counts, never summable |

---

## Ranking themes

Rank by **evidence**, not by which sounds most impressive. The user is about
to spend budget on the top item.

Score each theme on:

| Criterion | Strong | Weak |
|---|---|---|
| **Data completeness** | key columns well populated | heavy nulls or represented nulls in dimensions |
| **Temporal depth** | 2+ years, still loading | short history, or stale |
| **Relationship confidence** | declared or tested FKs, high match rates | suspected joins, low match rates |
| **Grain clarity** | verified, unambiguous | fan-out or duplicates unresolved |
| **Measure quality** | additive facts present | only non-additive or derived values |
| **Business obviousness** | the process is self-evidently something a business measures | you had to reach for it |

Then label honestly:

- **Solid** — clean data, verified relationships, sufficient history. Buildable
  now.
- **Moderate** — usable with named caveats. Say exactly what the caveats cost.
- **Speculative** — the shape suggests it, but quality, gaps, or unproven joins
  mean it needs confirmation first.

**Do not pad the list.** Three solid themes beat eight where five are
speculative — a long list reads as thoroughness while actively degrading the
decision it's meant to support. If only one theme is real, say that, and say
what would need to change for the others to become real.

---
