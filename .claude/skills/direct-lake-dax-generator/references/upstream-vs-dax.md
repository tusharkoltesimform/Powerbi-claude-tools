# DAX or Upstream? The Direct Lake Placement Decision

Direct Lake changes where calculation logic *should* live, not what DAX can
express. The documented posture:

> "Direct Lake depends on data preparation being done in the data lake. Data
> preparation can be done by using various tools, such as Spark jobs for Fabric
> lakehouses, T-SQL DML statements for Fabric warehouses, dataflows, pipelines,
> and others, which helps ensure that data preparation logic is performed upstream
> in the architecture to maximize reusability."

The decision framework below is a synthesis: each individual criterion is
supported by the documentation, but the framework as an artifact is not a
published Microsoft recommendation. Treat it as a defensible default, not gospel.

---

## 1. Decision tree

```
1. Is the calculation ROW-LEVEL (one value per fact/dim row)?
   YES → It CANNOT be a calculated column on Direct Lake. It must go upstream,
         OR be restructured into an aggregate-only expression. → 2
   NO  → It's an aggregate. It CAN be a measure. → 4

2. Can the row-level logic be algebraically deferred to the aggregate?
   (Is it additive/distributive? SUM(a)-SUM(b) IS; SUM(a*b) is NOT)
   YES → Write it as a measure over existing columns. Cheapest option:
         no storage cost, no refresh cost, 2 column loads.
         Margin = SUM(Sales[Amount]) - SUM(Sales[Cost])
   NO  → Materialize upstream. → 3

3. WHERE upstream?
   - Deterministic, needed by >1 consumer, stable schema
       → Delta table column in the GOLD layer (Spark / T-SQL / Dataflow Gen2),
         V-Order enabled. THIS IS THE DEFAULT ANSWER.
   - Needed only for this one model, cheap to express in SQL
       → SQL view MATERIALIZED as a Delta table, or a lakehouse materialized
         view. NEVER a plain non-materialized view — that is a fallback trigger.
   - Author has no write access to the lakehouse (self-service analyst)
       → IMPORT-mode table in a composite model (Direct Lake on OneLake ONLY),
         and use Power Query there.

4. It's an aggregate measure. Is it column-lean?
   Count C (columns) + R (relationships); flag high-cardinality/string columns.
   - C small, no strings, no iterator over the fact → SHIP IT.
   - Iterating the fact and multiplying columns → precompute upstream (step 3).
   - Doing string work → move the derived string upstream (step 3).
   - Aggregating repeatedly at a fixed high grain (per order, per
     customer-month) → build an AGGREGATE DELTA TABLE at that grain +
     relationship. User-defined aggregations are NOT supported on Direct Lake,
     so it must be a real table.
```

The escape hatch in step 3 is documented: *"if the semantic model author doesn't
have the ability to modify the source item… augmenting the model with Import
storage mode tables might be a good choice, because Import mode supports data
preparation by using Power Query."* Remember this requires the **OneLake** flavor —
composite models are not supported on Direct Lake on SQL.

---

## 2. Criteria table

| Criterion | Push upstream (Delta column / table) | Keep in DAX (measure) |
|---|---|---|
| **Granularity** | Row-level result needed | Aggregate over a filter context |
| **Additivity** | Non-additive row math (`SUMX(a*b)`) | Additive/distributive (`SUM(a) ± SUM(b)`) |
| **Filter-context dependence** | None — value is intrinsic to the row | Must respond to slicers/user selection → **cannot** be materialized |
| **Cardinality of result** | Low (flags, bands, codes) → excellent compression | n/a |
| **Cardinality it would otherwise force** | Measure would load a >~1M-distinct or string column | Measure touches only int/low-cardinality columns |
| **Reusability** | Multiple models/reports/notebooks need it | One measure in one model |
| **Refresh cost** | Deterministic; changes only when source data changes | Changes per user interaction |
| **Support risk** | Would-be calculated column / calculated table / SQL view → must be materialized | Fully supported DAX (calc groups, field params, what-if) |
| **Storage cost** | Adds a column to every row — cheap if low cardinality, expensive if high | Zero storage |
| **Latency** | As fresh as the last ETL + framing | Always current as of last framing |

---

## 3. The "don't materialize this" counter-list

Do **not** push upstream when:

- **The result depends on the user's filter selection.** Any time-intelligence-
  to-date, any ranking, any share-of-total. Materializing these creates a
  combinatorial explosion of columns — one per possible selection.
- **The result is a ratio or an average.** Materialize the **numerator and
  denominator** columns; never the ratio. A materialized ratio cannot be
  re-aggregated correctly.
- **The materialized column would be high-cardinality with no reuse.** You would
  be trading a one-off formula-engine cost for a *permanent* transcoding cost on
  every cold query that touches that column.
- **Adding the column would breach the on-disk size guardrail.** Column count
  doesn't change row-group or Parquet-file counts, but it does grow model size on
  disk, and F2–F32 cap at 10–40 GB. (Max model size on disk is evaluated at model
  level and affects all queries; the other guardrails are evaluated per query.)

---

## 4. Worked examples

### 4a. Non-additive row math → precomputed Delta column

Row-level, non-additive, filter-independent, reusable → textbook upstream case.

```dax
-- BEFORE: 3 fact columns, cold-loads all three
Net Revenue =
SUMX ( Sales, Sales[Quantity] * Sales[UnitPrice] * ( 1 - Sales[DiscountPct] ) )
```
```sql
CREATE OR REPLACE TABLE gold.Sales
TBLPROPERTIES (
    'delta.parquet.vorder.enabled'      = 'true',
    'delta.autoOptimize.optimizeWrite'  = 'true',
    'delta.autoOptimize.autoCompact'    = 'true'
) AS
SELECT
    s.*,
    CAST(s.Quantity * s.UnitPrice * (1 - s.DiscountPct) AS DECIMAL(19,4)) AS NetRevenue
FROM silver.Sales s;
```
```dax
-- AFTER: 1 column, C=1 R=0 H=0
Net Revenue = SUM ( Sales[NetRevenue] )
```

**Do not also materialize** `Net Revenue YTD` or `Net Revenue % of Total` — those
are filter-context-dependent and stay in DAX, now cheaply, over the new column.

### 4b. Additive math → stays in DAX, no upstream work at all

`Margin` looks like a calculated column but is distributive, so it never needed
storage.

```dax
Margin       := SUM ( Sales[Amount] ) - SUM ( Sales[Cost] )      -- C=2
Margin %     := DIVIDE ( [Margin], SUM ( Sales[Amount] ) )       -- reuses the same 2 columns
```

Counter-example that is *not* distributive and therefore must go upstream:
`SUMX(Sales, Sales[Qty] * Sales[Price])` ≠ `SUM(Qty) * SUM(Price)`.

### 4c. String derivation → low-cardinality Delta column

```dax
-- BEFORE: loads a string column, per-value FE work, no SE push-down
Region Code = CONCATENATEX ( VALUES ( Store[City] ), UPPER ( LEFT ( Store[City], 3 ) ), ", " )
```
```sql
ALTER TABLE gold.Store ADD COLUMN CityCode STRING;   -- or rebuild via CTAS
-- populate: UPPER(LEFT(City, 3))
```
```dax
-- AFTER: references a small, highly compressible column
Region Code = CONCATENATEX ( VALUES ( Store[CityCode] ), Store[CityCode], ", " )
```

### 4d. Complex predicate → upstream boolean flag

```dax
-- BEFORE: drags the wide Sales[Notes] string column into memory
Flagged Amount =
CALCULATE (
    SUM ( Sales[Amount] ),
    FILTER ( ALL ( Sales ), Sales[Amount] > 100 && LEN ( Sales[Notes] ) > 5 )
)
```
```sql
SELECT s.*,
       (s.Amount > 100 AND LENGTH(s.Notes) > 5) AS IsFlagged   -- BOOLEAN
FROM silver.Sales s;
```
```dax
-- AFTER: boolean filter — the cheapest column type Direct Lake can load
Flagged Amount = CALCULATE ( SUM ( Sales[Amount] ), Sales[IsFlagged] = TRUE () )
```

### 4e. Missing relationship → upstream integer key, then a physical relationship

```dax
-- BEFORE: TREATAS materializes distinct string values on both sides
Budget Matched Sales =
CALCULATE ( [Total Sales], TREATAS ( VALUES ( Budget[ProductCodeText] ), Product[ProductCodeText] ) )
```
```sql
CREATE OR REPLACE TABLE gold.Budget AS
SELECT b.*, p.ProductKey
FROM silver.Budget b
JOIN gold.Product p ON p.ProductCodeText = b.ProductCodeText;
```
Create `Budget[ProductKey] -> Product[ProductKey]` (single direction), then:
```dax
Budget Matched Sales = CALCULATE ( [Total Sales] )
```
Now the engine builds a reusable join index on integer keys instead of
re-materializing string value sets on every query.

### 4f. Repeated high-grain aggregate → aggregate Delta table

If every report page computes something per customer-month, stop recomputing it
from the raw grain. User-defined aggregations are unsupported, so build a real
table:

```sql
CREATE OR REPLACE TABLE gold.SalesByCustomerMonth
TBLPROPERTIES ('delta.parquet.vorder.enabled' = 'true') AS
SELECT CustomerKey, int(DateKey/100) AS MonthKey,
       SUM(NetRevenue) AS NetRevenue, COUNT(*) AS OrderLines
FROM gold.Sales
GROUP BY CustomerKey, int(DateKey/100);
```

Relate it to `Customer` and a `Month` dimension, and route the relevant measures
there explicitly. It is documented as *"acceptable to maintain multiple copies of
tables optimized for different consumption patterns… Storage is inexpensive
relative to compute."*

### 4g. Analyst with no lakehouse write access

If the user cannot write to the lakehouse and the model is **Direct Lake on
OneLake**, add an Import-mode table in a composite model and do the prep in Power
Query. If the model is **Direct Lake on SQL**, composite models are not supported —
the only paths are (a) get the change made upstream, or (b) express the logic as an
aggregate measure and accept the column cost. Say this plainly rather than
proposing an unsupported design.
