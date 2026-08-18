# Direct Lake DAX Anti-Pattern Catalogue

## How to read the Class column

| Class | Meaning | Confidence |
|---|---|---|
| **HARD** | Not supported. Errors, refuses to deploy, or fails at query time. | Documented in *Direct Lake overview*. |
| **FALLBACK** | Documented DirectQuery-fallback trigger on the SQL-endpoint flavor; a hard failure on the OneLake flavor. | Documented in *How Direct Lake works*. |
| **SLOW-DL** | Valid, supported DAX that is disproportionately worse **cold** on Direct Lake than in Import, because of extra column loads, join-index builds, or FE materialization. | **Heuristic.** No authoritative Microsoft "bad DAX for Direct Lake" list exists. These entries are reasoned from the documented transcoding and join-index mechanics. State the mechanism, then verify by measurement. |
| **SLOW-ANY** | Classic DAX inefficiency, equally bad in Import. Included because you will meet it — but never present it as Direct-Lake-specific. | Standard DAX practice. |

**Honesty rule:** when recommending a SLOW-DL rewrite, say which cost it reduces.
Chris Webb's empirical finding is that `FILTER()` vs a direct column predicate
loads *identical* columns for additive measures — so such a rewrite improves the
query plan, not the acquisition cost. Do not conflate the two.

---

## 1. Calculated column referencing a Direct Lake column — HARD

```dax
-- ILLEGAL on both Direct Lake flavors
Sales[Margin] = Sales[Amount] - Sales[Cost]
```

*Direct Lake overview*: calculated columns → **"No"** for both flavors.
*"Calculated columns and calculated tables that reference columns or tables in
Direct Lake storage mode… Not supported."*

Two legal rewrites, in preference order:

```dax
-- (a) If the logic is additive/distributive, it never needed to be a column.
Margin := SUM ( Sales[Amount] ) - SUM ( Sales[Cost] )   -- 2 column loads, zero storage
```

```sql
-- (b) Otherwise materialize it upstream.
CREATE OR REPLACE TABLE gold.sales
TBLPROPERTIES ('delta.parquet.vorder.enabled' = 'true') AS
SELECT *, Amount - Cost AS Margin
FROM silver.sales;
```

Bucketing is the classic case that *must* go upstream, and it lands as an ideal
low-cardinality column:

```dax
-- BEFORE (illegal)
Customer[AgeBand] =
SWITCH ( TRUE (), Customer[Age] < 25, "<25", Customer[Age] < 45, "25-44", "45+" )
```
```sql
-- AFTER: a 3-value column — near-perfect RLE compression
CREATE OR REPLACE TABLE gold.Customer AS
SELECT c.*,
       CASE WHEN c.Age < 25 THEN '<25'
            WHEN c.Age < 45 THEN '25-44'
            ELSE '45+' END AS AgeBand
FROM silver.Customer c;
```

> Note: community reporting from Fabric Conference 2025 suggested calculated
> tables would ship before calculated columns for Direct Lake. Calculated columns
> were still unsupported as of the docs this skill was built from. Re-check
> current status before asserting permanence.

## 2. Calculated table over Direct Lake tables — HARD (SQL) / preview (OneLake)

```dax
-- ProductAgg = SUMMARIZE ( Sales, Product[Cat], "T", SUM ( Sales[Amt] ) )
```

*Direct Lake overview*: calculated tables = **"Yes (preview) – calculated tables
are supported for Direct Lake on OneLake"**; **"No"** for Direct Lake on SQL
*"except calculation groups, what-if parameters, and field parameters, which
implicitly create calculated tables"*.

Rewrite: build the aggregate as a real Delta table in the gold layer, add it as a
second Direct Lake table, and relate it. On the SQL flavor, never a calculated
table. On OneLake, a calculated table is legal but is still a preview feature —
prefer a real table for anything production.

## 3. Table sourced from a non-materialized SQL view — FALLBACK

Named fallback condition. For the OneLake flavor: *"It isn't supported to create a
Direct Lake on OneLake table based on a non-materialized SQL view."*

```sql
-- Fix: materialize
CREATE TABLE gold.sales_enriched AS SELECT ... FROM silver.sales s JOIN ...;
```

Or use a **lakehouse materialized view** — *"You can instead use a lakehouse
materialized view because Delta tables are created."*

## 4. Row-level arithmetic inside an iterator over the fact table — SLOW-DL

The single highest-leverage Direct Lake rewrite.

```dax
-- BEFORE: 3 fact columns + 1 relationship
Net Revenue =
SUMX (
    Sales,
    Sales[Quantity] * Sales[UnitPrice] * ( 1 - Sales[DiscountPct] )
)
```

Mechanism: cold, this forces transcoding of `Quantity`, `UnitPrice`,
`DiscountPct`, plus (if `RELATED` is involved) the FK dictionary, the one-side PK
segments, and a join-index build. Import mode pays none of this. High-cardinality
`UnitPrice`/`DiscountPct` amplify the global-dictionary merge.

```sql
-- Upstream (Spark SQL, gold layer)
CREATE OR REPLACE TABLE gold.Sales
TBLPROPERTIES ('delta.parquet.vorder.enabled' = 'true') AS
SELECT
    s.*,
    CAST(s.Quantity * s.UnitPrice * (1 - s.DiscountPct) AS DECIMAL(19,4)) AS NetRevenue
FROM silver.Sales s;
```
```dax
-- AFTER: 1 column, pure VertiScan aggregation
Net Revenue = SUM ( Sales[NetRevenue] )
```

## 5. Materializing the fact grain inside a measure — SLOW-DL

```dax
-- BEFORE
BadTop =
SUMX (
    ADDCOLUMNS (
        SUMMARIZE ( Sales, Sales[OrderID] ),
        "@amt", CALCULATE ( SUM ( Sales[Amount] ) )
    ),
    [@amt]
)
```

Mechanism: `Sales[OrderID]` is typically the highest-cardinality column in the
model. Materializing it forces the largest dictionary merge in the model into
memory and holds a very large intermediate table in the formula engine. In Import
the column is already resident; here it is not.

Rewrites, in preference order:
1. Aggregate at a lower grain if the business question allows it.
2. Build the per-order grain as a real Delta table + relationship, then aggregate
   that table.
3. If order-grain logic is unavoidable, group on a low-cardinality column and
   prefer `KEEPFILTERS` over materialization.

## 6. `DISTINCTCOUNT` on a high-cardinality string column — SLOW-DL

```dax
-- BEFORE
Active Customers = DISTINCTCOUNT ( Sales[CustomerEmail] )
-- AFTER (CustomerKey is an INT surrogate produced in the gold layer)
Active Customers = DISTINCTCOUNT ( Sales[CustomerKey] )
-- CHEAPER STILL, if a proper Customer dimension exists
Active Customers = COUNTROWS ( Customer )
```

Documented support: *"use integer data types instead of strings where possible and
avoid storing integers as strings"*; *"Columns with lower cardinality benefit from
dictionary encoding"*; *"High cardinality columns (columns with many unique
values) can slow down performance."*

## 7. String manipulation in a measure — SLOW-DL

```dax
-- BEFORE
Region =
CONCATENATEX ( VALUES ( Store[City] ), UPPER ( LEFT ( Store[City], 3 ) ), ", " )
```

Loads a string column and then does per-value formula-engine work with no
storage-engine push-down. Also note: *"The length of string column values is
limited to 32,764 Unicode characters."*

Rewrite: derive `Store[CityCode]` (low-cardinality) upstream and reference it.
Any measure doing `LEFT`, `SEARCH`, `SUBSTITUTE`, `FORMAT`, or `CONCATENATEX` over
a **fact** column is a signal to move that logic upstream.

## 8. `TREATAS` as a substitute for a missing relationship — SLOW-DL

```dax
-- BEFORE
Budget Matched Sales =
CALCULATE (
    [Total Sales],
    TREATAS ( VALUES ( Budget[ProductCodeText] ), Product[ProductCodeText] )
)
```

Mechanism: materializes the distinct values of a usually high-cardinality, often
string column on both sides in the formula engine, instead of using the prebuilt
join index the engine would have created for a real relationship. Documented
join-index behavior: *"To build the join indexes, Direct Lake must load the
dictionaries of the key columns participating in the relationship and the column
segments of the primary key column."*

```dax
-- AFTER: gold layer adds Budget[ProductKey] (INT); create the physical
-- relationship Budget[ProductKey] -> Product[ProductKey], then:
Budget Matched Sales = CALCULATE ( [Total Sales] )
```

Where a real relationship is genuinely impossible, `TREATAS` remains the right
tool — but push a matching **integer** key upstream so it treats integers, not
strings.

## 9. `LOOKUPVALUE` inside an iterator — SLOW-DL

```dax
-- BEFORE
Revenue USD =
SUMX (
    Sales,
    Sales[Amount]
        * LOOKUPVALUE ( FxRate[Rate], FxRate[Date], Sales[OrderDate],
                        FxRate[Currency], Sales[CurrencyCode] )
)
```
```dax
-- AFTER (a): rate resolved upstream into the fact table
Revenue USD = SUM ( Sales[AmountUSD] )

-- AFTER (b): rate must stay dynamic — iterate a low-cardinality grouping
Revenue USD =
SUMX (
    VALUES ( FxRate[FxKey] ),
    CALCULATE ( SUM ( Sales[Amount] ) ) * SELECTEDVALUE ( FxRate[Rate] )
)
```

## 10. Complex `FILTER` predicate over `ALL(fact)` — SLOW-DL

```dax
-- BEFORE: drags Sales[Notes] (wide string) into memory
Flagged Amount =
CALCULATE (
    SUM ( Sales[Amount] ),
    FILTER ( ALL ( Sales ), Sales[Amount] > 100 && LEN ( Sales[Notes] ) > 5 )
)
```
```dax
-- AFTER: Sales[IsFlagged] BOOLEAN computed in Spark
Flagged Amount = CALCULATE ( SUM ( Sales[Amount] ), Sales[IsFlagged] = TRUE () )
```

Boolean columns are the cheapest possible thing Direct Lake can load. Note the
precise claim here: the win is both fewer columns (`Notes` never loads) **and** a
better query plan — unlike the additive case, where `FILTER` vs a column predicate
loads the same columns.

## 11. `USERELATIONSHIP` on an inactive relationship — SLOW-DL (mild), acceptable

```dax
ShipSales = CALCULATE ( [Sales], USERELATIONSHIP ( Sales[ShipDate], 'Date'[Date] ) )
```

Not a fallback trigger and fully supported. Cost is one extra column load plus one
extra join-index build per alternate relationship used. **Usually fine — just
budget for it.** If the alternate date drives most reports, a role-playing date
dimension (a second physical Date table, or a `ShipDateKey` on the fact) makes the
join index reusable and the intent explicit. There is **no benchmark** showing a
second Date table is measurably faster than `USERELATIONSHIP` on Direct Lake —
do not claim one.

## 12. Bi-directional cross-filtering — SLOW-DL (unverified for Direct Lake)

Extrapolated only: filter propagation in both directions implies key columns and
join indexes on both sides may be loaded even for queries that logically need one
direction. **No Direct Lake-specific source exists for this.** Bi-di is a
well-documented Import-mode performance and correctness hazard regardless, which
is sufficient reason to avoid it.

Rewrite: single-direction relationships plus `CROSSFILTER` inside the one measure
that needs the other direction, so the cost is scoped to that measure rather than
every query.

## 13. Unsupported data types and relationship shapes — HARD

| Issue | Documented statement | Fix |
|---|---|---|
| Complex Delta types, Binary, GUID | *"Direct Lake storage mode tables don't support complex Delta table column types. Binary and GUID semantic types are also unsupported. You must convert these data types into strings or other supported data types."* | Cast upstream. For GUID keys, replace with an integer surrogate key — also the right call for join-index and dictionary cost |
| `NaN` / non-numeric floats | *"Non-numeric floating point values, such as NaN (not a number), aren't supported."* | Clean in Spark/SQL before landing (`nanvl`, `NULLIF`) |
| Mismatched relationship types | *"Table relationships require the data types of related columns to match."* | Enforce type parity in the gold layer |
| Non-unique one-side | *"One-side columns of relationships must contain unique values. Queries fail if duplicate values are detected in a one-side column."* | Enforce uniqueness in the gold layer + a data-quality check. This is a **runtime query failure**, not a warning — and web modeling *"no queries are issued to validate cardinality or cross filter selections for relationships"* |
| String > 32,764 chars | *"The length of string column values is limited to 32,764 Unicode characters."* | Truncate or split upstream |

## 14. Auto date/time — HARD on the SQL flavor

*Direct Lake overview*: auto date/time is **"Supported"** for Direct Lake on
OneLake, **"Not supported"** for Direct Lake on SQL. *"Marking your own date table
as a date table and creating relationships using date columns is supported."*

Rule: always ship an explicit Date dimension table in the lakehouse and mark it as
a date table. Never write `Sales[Date].[Year]`.

## 15. Model-level features that are simply unavailable — HARD

| Feature | Status | Do this instead |
|---|---|---|
| Model table partitions | No, both flavors — *"however partitioning can be done at the Delta table level"* | Partition the Delta table on a low-cardinality column (see `delta-layout.md`) |
| User-defined aggregations (`Manage aggregations`) | No, both flavors | Build a real aggregate Delta table + relationship and route measures explicitly, or rely on on-demand loading |
| Hybrid tables / incremental-refresh partitions | No, both flavors | Direct Lake is already live to the lake via framing + automatic updates; the use case largely disappears |
| Composite models | Yes on OneLake; not supported on Direct Lake on SQL (you can still build a composite model *on top of* the published model in Desktop) | See the Import-mode escape hatch in `upstream-vs-dax.md` |
| MDX clients / Analyze in Excel | Partial. *"Session-scoped MDX statements, such as named sets, calculated members, default members, etc. are not supported. Query-scoped MDX statements, such as the 'WITH' clause, are supported. Direct Lake table user-defined hierarchies are not supported. Import table user-defined hierarchies are supported even with Direct Lake tables in the semantic model."* | If Excel users need hierarchies, put that dimension in Import storage mode in a composite model (OneLake flavor only) and keep the fact in Direct Lake |
| XMLA-created but unrefreshed tables | *"Queries involving unprocessed tables return an error"* (OneLake) / fall back to DirectQuery, or fail if fallback is disabled (SQL) | Always refresh (frame) after adding tables via TOM/TMSL |

---

## Supported, but with a residency nuance

| Feature | Status | Authoring guidance |
|---|---|---|
| **Field parameters** | Supported. *"calculation groups, what-if parameters, and field parameters, which implicitly create calculated tables, and calculated tables that don't reference Direct Lake columns or tables are supported in all scenarios."* | A field parameter that can select N columns means **any** of those N may be cold-loaded on user interaction. Keep the list short, prefer low-cardinality columns, consider pre-warming exactly those columns via a perspective |
| **What-if parameters** | Supported | No column cost — the generated table doesn't reference Direct Lake columns |
| **Calculation groups** | Supported for Direct Lake | Each calculation item may expand into a different set of column references, so each has a different residency profile. **Benchmark the worst calculation item, not the default one** |
| **Dynamic format strings** | Supported (same mechanism as calculation-group format strings) | If the format-string expression references a data column (e.g. a currency code), that column plausibly joins the residency set — **this is undocumented**; verify with `INFO.STORAGETABLECOLUMNS()` before asserting. Either way, prefer format strings driven by a small dimension column over a fact column |
| **Any DAX function** | No documented list of DAX functions is unsupported in Direct Lake measures | Never tell a user a function is "banned in Direct Lake". The limits are on model objects and data types, not measure expressions |

---

## Classic DAX inefficiencies (SLOW-ANY) — fix them, but label them correctly

```dax
-- BEFORE: repeated sub-expression
YoY % =
DIVIDE (
    [Sales] - CALCULATE ( [Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) ),
    CALCULATE ( [Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
)
```
```dax
-- AFTER
YoY % =
VAR Cur = [Sales]
VAR Pri = CALCULATE ( [Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
RETURN DIVIDE ( Cur - Pri, Pri )
```

SQLBI: *"Using DAX variables (VAR … RETURN …) is a best practice not only for
readability, but also for performance. Variables allow you to compute an
expression once and reuse it."*

`SUMMARIZECOLUMNS` inside a measure is the most common generated-DAX bug: it does
not honor the surrounding filter context the way authors expect, giving wrong
results as well as poor performance. Use `CALCULATETABLE` + `SUMMARIZE`/`GROUPBY`,
or restructure to an iterator over a low-cardinality grouping.

---

## Positive rule set, in priority order

1. **Aggregate a precomputed column; don't compute row-by-row.**
   `SUM(Sales[NetAmount])` beats `SUMX(Sales, Qty*Price*(1-Disc))` by more on
   Direct Lake than in Import, because it is 1 column load instead of 3.
2. **Prefer integer keys and low-cardinality columns everywhere.**
3. **Minimize column touch count.** Never reference a descriptive column "for
   readability" when an integer key would do.
4. **Prefer physical relationships** over `TREATAS`/`LOOKUPVALUE`/`INTERSECT` —
   join indexes are engine-built and reused.
5. **Use variables.**
6. **Keep the measure's worst-case column set narrow**, not just the common path.
   Dependencies per `INFO.CALCDEPENDENCY()` are static, so a 6-branch `SWITCH`
   declares the union of all 6 branches' columns. Whether an untaken branch's
   column is actually *loaded* is **undocumented** — test with
   `DICTIONARY_ISRESIDENT` before asserting either way.
7. **Boolean/flag columns are nearly free.** `CALCULATE([Sales],
   Sales[IsReturn] = FALSE())` is the cheapest possible filter.
8. **Don't fight the engine on strings.** String manipulation over a fact column
   always means "move this upstream".
