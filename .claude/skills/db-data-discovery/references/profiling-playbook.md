# Profiling Playbook

Column-level profiling checklist and dialect-portable SQL patterns. Read this
during Phase 2 (content discovery) and Phase 3 (relationship discovery).

All patterns assume **read-only** access and bounded result sets. Substitute
the dialect's limit clause: `LIMIT n` (Postgres/MySQL/SQLite), `TOP n`
(SQL Server), `FETCH FIRST n ROWS ONLY` (Oracle/DB2/ANSI).

---

## The three levels of discovery

Run them in order. Each level is cheaper than the next and narrows what the
next level has to look at.

| Level | Question | Source | Cost |
|---|---|---|---|
| **Structure** | What objects exist and how are they declared? | catalog views only | near-free |
| **Content** | What is actually *in* the columns? | sampled table reads | moderate |
| **Relationship** | How do the tables connect, really? | targeted joins | highest |

Skipping straight to content discovery on every table is the classic way to
burn an afternoon and a production database's CPU budget.

---

## Level 1 — Structure discovery (catalog only)

Never use `COUNT(*)` for inventory sizing. Every engine keeps approximate row
counts in the catalog.

| Engine | Tables & columns | Approx. row counts | Constraints |
|---|---|---|---|
| PostgreSQL | `information_schema.tables` / `.columns` | `pg_class.reltuples` | `pg_constraint` |
| SQL Server | `information_schema.*`, `sys.tables` | `sys.dm_db_partition_stats.row_count` | `sys.foreign_keys` |
| MySQL/MariaDB | `information_schema.*` | `information_schema.tables.table_rows` | `information_schema.key_column_usage` |
| Oracle | `all_tables`, `all_tab_columns` | `all_tables.num_rows` (stale if stats old) | `all_constraints`, `all_cons_columns` |
| SQLite | `pragma_table_info`, `sqlite_master` | `COUNT(*)` (cheap; small DBs) | `pragma_foreign_key_list` |

Portable-ish starting point:

```sql
SELECT table_schema, table_name, column_name, ordinal_position,
       data_type, is_nullable, character_maximum_length,
       numeric_precision, numeric_scale, column_default
FROM information_schema.columns
WHERE table_schema NOT IN ('information_schema','pg_catalog','sys','mysql')
ORDER BY table_schema, table_name, ordinal_position;
```

Caveats worth remembering: Oracle's `num_rows` is only as fresh as the last
stats gather — say so if the numbers look implausible. MySQL's `table_rows` is
an estimate on InnoDB and can be off by double digits of percent. Both are
still the right tool for triage; just don't quote them as exact.

Also pull **indexes**. An index on a column nobody would filter by is a hint
that someone *does* filter by it — free insight into how the system is used.

---

## Level 2 — Content discovery (column profiling)

### The profiling dimensions

Profile against these. Not every column needs every dimension — match the
dimension to the column's suspected role.

| Dimension | Measures | Decides |
|---|---|---|
| **Completeness** | null %, blank %, zero %, represented-null % | Is this usable at all? Slicer or not? |
| **Uniqueness / cardinality** | `COUNT(DISTINCT)` vs row count | key / dimension attribute / free text |
| **Range** | min, max, avg, stddev; min/max length | outliers, sentinels, type sizing |
| **Distribution** | top-N value frequency, skew | is a "category" actually categorical? |
| **Pattern & format** | consistent shape, casing, padding | join-safety, cleanup effort |
| **Inferred type** | does the content match the declared type? | hidden modelling work |
| **Overloading** | does one column carry two meanings? | hidden business rules |

### One-pass profile per table

Cheapest useful shape — one scan, many metrics. Add columns as needed:

```sql
SELECT
  COUNT(*)                                              AS row_count,
  COUNT(order_id)                                       AS order_id_non_null,
  COUNT(DISTINCT order_id)                              AS order_id_distinct,
  COUNT(customer_id)                                    AS customer_id_non_null,
  COUNT(DISTINCT customer_id)                           AS customer_id_distinct,
  MIN(order_date)                                       AS order_date_min,
  MAX(order_date)                                       AS order_date_max,
  MIN(amount)                                           AS amount_min,
  MAX(amount)                                           AS amount_max,
  AVG(amount)                                           AS amount_avg,
  SUM(CASE WHEN amount < 0 THEN 1 ELSE 0 END)           AS amount_negative
FROM sales.orders;
```

On a large table, profile a bounded sample instead and **record the sample
size**:

```sql
SELECT ... FROM (SELECT * FROM sales.orders LIMIT 100000) s;
```

Sampling caveat that matters: `LIMIT` without `ORDER BY` returns whatever the
storage layer hands over first — often insertion order, which correlates with
date. A `LIMIT` sample of a time-ordered table can silently profile only the
oldest rows. Where the engine offers real sampling (`TABLESAMPLE SYSTEM (1)`
in Postgres/SQL Server, `SAMPLE(1)` in Oracle) prefer it, and say in the
output which method was used.

### Represented nulls

The highest-value cheap check, and the one most often missed. A column can be
100% "complete" and entirely useless.

```sql
SELECT status, COUNT(*) AS n
FROM sales.orders
GROUP BY status
ORDER BY n DESC
LIMIT 25;
```

Watch for: `'N/A'`, `'NA'`, `'UNKNOWN'`, `'NULL'` (the string), `''`, `'-'`,
`0`, `-1`, `9999-12-31`, `1900-01-01`, `1970-01-01`. Sentinel dates in
particular will wreck any time-based measure that doesn't exclude them.

### Cardinality interpretation

Let `d = COUNT(DISTINCT col)` and `n = COUNT(*)`.

| Signal | Reading |
|---|---|
| `d = n`, no nulls | key candidate — verify it's stable, not a rowid |
| `d` small (say < 50) and stable | dimension attribute; good slicer |
| `d` moderate, `d << n` | dimension key, or a genuine mid-cardinality attribute |
| `d ≈ n` but not a key | free text, or a natural key like an email |
| `d = 1` | dead column; note and move on |
| `d = 2` | boolean in disguise — check the values, not the type |

Skew check before trusting any low-cardinality column as a slicer: if the top
value is 95%+ of rows, it will not segment anything useful.

### Additivity classification

Do this for every numeric column. It determines what can become a measure and
is the most consequential judgement in Phase 2.

| Class | Test | Examples | BI consequence |
|---|---|---|---|
| **Additive** | sums correctly across *all* dimensions incl. time | quantity, line amount, cost | plain `SUM` measure |
| **Semi-additive** | sums across everything *except* time | account balance, inventory on hand, headcount | needs `LASTDATE`/closing-balance handling |
| **Non-additive** | never sums | unit price, rate, %, ratio, score | must be recomputed from components, never summed |

The classic failure: a `unit_price` column summed into a "total price". Flag
non-additive columns explicitly in the output so the modelling step can't make
that mistake.

### Type mismatch detection

Dates, numbers and booleans stored as text are extremely common in exported or
legacy systems, and each one is real modelling work.

```sql
-- text column that looks numeric? (Postgres regex; use LIKE patterns elsewhere)
SELECT COUNT(*) AS total,
       SUM(CASE WHEN col ~ '^-?[0-9]+(\.[0-9]+)?$' THEN 1 ELSE 0 END) AS numeric_shaped
FROM t;
```

Also check min/max **string length** on text columns: a `VARCHAR(4000)` whose
longest value is 3 characters is a code column, and a `VARCHAR(50)` running at
exactly 50 for many rows is probably truncated data.

### Attribute overloading

One column, two meanings. Spot it by profiling value patterns rather than
values: a `status` column where some values are states (`OPEN`, `CLOSED`) and
others are reasons (`CX_CUSTOMER`, `CX_FRAUD`) is two columns wearing a
trenchcoat. A `notes` field containing parseable codes is a business process
that never got a schema. Both are findings — they usually encode a rule
nobody documented, and they belong in the Phase 6 questions.

---

## Level 3 — Relationship discovery

### Declared foreign keys

Free and authoritative. Take them first.

```sql
-- PostgreSQL
SELECT tc.table_schema, tc.table_name, kcu.column_name,
       ccu.table_schema AS ref_schema, ccu.table_name AS ref_table,
       ccu.column_name AS ref_column
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage ccu
  ON tc.constraint_name = ccu.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY';
```

Absence of FKs means nothing about whether relationships exist — application-
enforced integrity is the norm in ORM-backed and warehouse schemas alike.

### Inferring undeclared relationships

Candidate generation, cheapest signals first:

1. **Name match** — `customer_id` in one table, `id`/`customer_id` PK in a
   table named `customer*`.
2. **Type compatibility** — same type and width. A `VARCHAR(10)` will not
   join cleanly to an `INT` without a cast, and the cast is a finding.
3. **Cardinality plausibility** — the parent side's distinct count should be
   at least the child side's distinct count of that column.

### Testing an inference — always

Never assert an untested join.

```sql
-- match rate: what fraction of child rows find a parent?
SELECT COUNT(*)                                    AS child_rows,
       COUNT(p.customer_id)                        AS matched,
       COUNT(*) - COUNT(p.customer_id)             AS orphans
FROM sales.orders c
LEFT JOIN sales.customer p ON c.customer_id = p.customer_id;
```

Reading the result:

| Match rate | Reading |
|---|---|
| ~100% | real relationship; use it |
| 90–99% | real, with orphans — soft deletes, late-arriving dims, or a broken load |
| 40–90% | probably a *filtered* relationship (subtype, or only some rows apply) |
| < 40% | likely coincidence, or you have the wrong parent table |

Then **check for fan-out**, which is where assumed grain goes wrong:

```sql
SELECT COUNT(*) AS joined_rows FROM sales.orders c
JOIN sales.customer p ON c.customer_id = p.customer_id;
```

If `joined_rows` exceeds `child_rows`, the "parent" is not unique on that key
— it's a many:many, or a versioned/SCD table needing a date predicate. That is
a finding worth reporting, not an inconvenience to work around.

### Cardinality direction

Establish and record it for each kept relationship:

```sql
SELECT COUNT(*) AS rows, COUNT(DISTINCT customer_id) AS distinct_keys
FROM sales.customer;   -- rows = distinct_keys -> unique parent -> 1:many
```

Many:many between two business entities means a bridge table exists (find it)
or is needed (say so).

### Slowly changing dimensions

`valid_from`/`valid_to`, `effective_date`/`end_date`, `is_current`,
`version`, or a `_history` twin table all mean the same thing: the entity
changes over time and the join needs a date predicate, not just a key. Missing
this produces silently wrong historical numbers — always flag it.

---

## Phase 4 — Temporal viability queries

```sql
SELECT DATE_TRUNC('month', order_date) AS month, COUNT(*) AS n
FROM sales.orders
WHERE order_date >= CURRENT_DATE - INTERVAL '24 months'
GROUP BY 1 ORDER BY 1;
```

Dialect notes: `DATE_TRUNC` is Postgres; SQL Server uses
`DATEFROMPARTS(YEAR(d), MONTH(d), 1)`, MySQL `DATE_FORMAT(d,'%Y-%m-01')`,
Oracle `TRUNC(d,'MM')`, SQLite `strftime('%Y-%m', d)`.

Judge four things: is it still loading (max date near today); how much history
(2+ years for YoY); is the volume curve smooth (a cliff marks a migration —
data before it may follow different rules); and what the natural time grain is
(event timestamp / daily snapshot / monthly close).

Also worth one query: does the table have *future* dates? Forecast rows,
sentinel `9999` dates, and timezone bugs all show up here.

---

## Quality flags worth reporting

Report only what you found, ordered by BI impact rather than abstract
severity:

| Flag | Detection | Blocks |
|---|---|---|
| Duplicate "unique" key | `COUNT(*)` > `COUNT(DISTINCT key)` | grain, joins, every measure |
| Orphaned FK rows | left-join match rate | dimension coverage; rows vanish from reports |
| Represented nulls | value-frequency scan | slicers, filters |
| Sentinel dates | min/max date | any time intelligence |
| Inconsistent casing/padding | `COUNT(DISTINCT col)` vs `COUNT(DISTINCT UPPER(TRIM(col)))` | joins, grouping |
| Stale table | max date vs today | the whole theme |
| Volume cliff | monthly counts | trending, YoY |
| Mixed-type text column | pattern check | modelling effort |
| Negative/zero in amounts | min, negative count | returns vs. errors — ask which |
| Dead column | `COUNT(DISTINCT) = 1` | nothing; just noise to exclude |

For each flag, the output needs three things: what it is, where it is, and
**what it blocks**. A quality flag with no stated consequence gets ignored by
the person reading the report.
