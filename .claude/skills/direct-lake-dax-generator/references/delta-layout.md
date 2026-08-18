# Delta Layout — Fix the Table, Not the DAX

MS Learn: *"The data layout in your Parquet files is as important for query
performance as a good semantic model design and well-tuned data analysis
expression (DAX) measures."* Everything below changes measure cost **without
touching a single DAX expression**. Check this before authoring or rewriting
anything.

---

## 1. V-Order — the single biggest lever

> "Direct Lake performance is optimal on V-Ordered Parquet files because
> V-Ordering increases the quality of RLE compression. Direct Lake can load
> tightly packed V-Ordered data faster than less compressed data."

> "Query performance is also optimal because V-Order compression enables
> VertiScan to compute results directly on top of compressed data, skipping the
> decompression step."

Quantified impact by consumer:

| Consumer | Effect of V-Order |
|---|---|
| **Power BI Direct Lake** | **40–60% improvement on cold-cache queries** |
| SQL analytics endpoint / Warehouse | ~10% read improvement |
| Spark | No read benefit; **15–33% slower writes** |

**V-Order is disabled by default in new Fabric workspaces.** A fresh lakehouse
serving Direct Lake is silently leaving 40–60% of cold performance on the
table. Check this — and fix it — before you touch a measure at all.

```python
# Enable at session level (default for all subsequent writes)
spark.conf.set('spark.sql.parquet.vorder.default', 'true')
```
```sql
-- Enable at table level
ALTER TABLE schema_name.table_name
SET TBLPROPERTIES ('delta.parquet.vorder.enabled' = 'true')
```
```sql
-- Rewrite an existing table with V-Order applied
OPTIMIZE schema_name.table_name VORDER
```

Verify with `labs.delta_analyzer(table_name)` — check the `VOrder enabled`
flag before attributing slowness to DAX.

---

## 2. Row groups → column segments, 1:1

> "There's a direct relationship between the total row group count of a Delta
> table and the segment count for each column of the corresponding semantic
> model table... if a Delta table has a large number of tiny row groups, a
> corresponding semantic model table also has a large number of tiny column
> segments. This structure negatively affects query performance."

> "Because Direct Lake prefers large column segments, the row groups of the
> source Delta tables should ideally be large."

Target sizes — two MS Learn pages give slightly different numbers; treat them
as one range:

| Source | Target |
|---|---|
| *Understand Direct Lake query performance* | 1M–16M rows; ~40M-row groups cause no significant problems; **<1M is a problem** |
| *Cross-workload table maintenance* | 8M+ rows per row group for best performance |

**Practical rule: ≥1M is the floor, 8–16M is the sweet spot, >16M is fine,
<1M is a defect.** Also check uniformity — *"the individual row group sizes
don't deviate too far from the average. Large variations can cause nonuniform
VertiScan load, resulting in less optimal query performance."*

### Local vs. global dictionaries — the transcoding tax of many files

> "The total row group count of a Delta table also directly affects
> dictionary transcoding performance because Parquet files use local
> dictionaries while Direct Lake semantic models use a global dictionary for
> each column... The higher the number of row groups, the higher the number of
> local dictionaries that Direct Lake must merge to create a global
> dictionary, and the longer it takes for transcoding to complete."

More, smaller row groups is a direct cold-query-latency cost independent of
V-Order or measure design.

---

## 3. `OPTIMIZE` / `VACUUM` / compaction

```sql
-- Basic optimization (compacts small files into larger ones)
OPTIMIZE schema_name.table_name

-- With V-Order for Direct Lake / Power BI consumers -- the one you want
OPTIMIZE schema_name.table_name VORDER

-- With Z-Order for queries that filter on specific columns together
OPTIMIZE schema_name.table_name ZORDER BY (column1, column2)

-- Preview which files would be rewritten, without doing it
OPTIMIZE schema_name.table_name DRY RUN

-- Remove files past the retention window (default 7 days)
VACUUM schema_name.table_name
VACUUM schema_name.table_name RETAIN 168 HOURS

-- Inspect write/maintenance history and operation metrics
DESCRIBE HISTORY schema_name.table_name
```

`OPTIMIZE` is a Spark SQL command — run it in a notebook, Spark job
definition, or the Lakehouse Maintenance interface. *"The SQL analytics
endpoint and Warehouse SQL query editor don't support this command."*

Enable auto-compaction so files stay a reasonable size between manual
`OPTIMIZE` runs:

```python
spark.conf.set('spark.databricks.delta.optimizeWrite.enabled', 'true')
spark.conf.set('spark.databricks.delta.autoCompact.enabled', 'true')
spark.conf.set('spark.microsoft.delta.targetFileSize.adaptive.enabled', 'true')
spark.conf.set('spark.microsoft.delta.optimize.fileLevelTarget.enabled', 'true')
```

Prefer table properties over session config — they persist across sessions:

```python
spark.sql("""
    CREATE TABLE schema_name.optimized_table (id INT, data STRING)
    TBLPROPERTIES (
        'delta.autoOptimize.optimizeWrite' = 'true',
        'delta.autoOptimize.autoCompact'   = 'true',
        'delta.parquet.vorder.enabled'     = 'true'
    )
""")
```

### The `OPTIMIZE` tradeoff

> "Running optimization replaces existing Parquet files, which invalidates the
> corresponding column segments in memory and forces Direct Lake to
> retranscode the affected data on the next query — a short-term cold-state
> penalty. However, the resulting fewer, larger, and more uniform segments
> improve long-term query performance. Balance these tradeoffs by optimizing
> infrequently, such as over weekends or at the end of the month."

### `VACUUM` danger for a framed model

> "Because a framed Direct Lake semantic model references a particular Delta
> commit version, you must ensure that the Delta table keeps this version
> until you refresh (frame) the model again to move it to the current
> version. Otherwise, users encounter query errors when the Direct Lake
> semantic model tries to access Parquet files that no longer exist."

Never `VACUUM` with a retention window shorter than your framing cadence.

---

## 4. Update patterns — the incremental-framing determinant

Ranked best to worst for Direct Lake:

1. **Incremental loading (append-only, no deletes).** *"The update process
   only inserts new data into a Delta table without affecting existing
   Parquet files and row groups. There are no deletes... This method works
   well with Direct Lake incremental framing. Delta table partitioning isn't
   necessary."* Follow with periodic `OPTIMIZE`.
2. **Batch with low-cardinality partitioning.** Deletes stay confined to the
   affected partitions.
3. **Stream processing.** *"Can cause a proliferation of small Parquet files
   and row groups"* — needs frequent `OPTIMIZE`.
4. **Batch without partitioning.** A 1-day delete out of 30 can rewrite 95% of
   files.
5. **`Overwrite` mode — worst possible pattern.** *"If you use the Overwrite
   option when loading data into an existing table, you erase the Delta log.
   This action means Direct Lake can't use incremental framing and must
   reload all the data, dictionaries, and join indexes."*

`UPDATE`/`MERGE` are as destructive as `DELETE` + append: *"Parquet files are
immutable and can't be modified. Below the surface, the update operation
removes existing Parquet files and adds new Parquet files."*

### The worked example — why partitioning matters more than any DAX change

A rolling-window delete of **548,665 rows** out of 1 billion, on an
**unpartitioned** table, replaced **all 8 Parquet files with 18 new ones**
(`numRemovedFiles: 8`, `numAddedFiles: 18`, `numCopiedRows: 999451335`) — a
full cold reload of the entire table. The **same delete**, on a table
partitioned by a 60-distinct-value `Month` column, touched **1 file /
~17M rows**. Same DAX measures, ~60× difference in cold cost. This is the
story to reach for when a user insists the fix must be in the measure: it
usually is not.

---

## 5. Partitioning strategy

> "Choosing a low-cardinality partition column is crucial for query
> performance. As a best practice, the column should have fewer than 100–200
> distinct values."

Docs' worked example: `DateID` had 1,825 distinct values — too high. Derived
`Month = int(DateID/100)` gives 60 values — good.

```python
# Cardinality check before partitioning (verbatim pattern from the docs)
distinct_count = table_df.select(column_name).distinct().count()
if distinct_count <= 200:
    table_df.write.format("delta").partitionBy(column_name).save(f"Tables/{table_name}_by_date_id")
```

Model table partitions do not exist in Direct Lake (*"No"* for both flavors)
— *"however partitioning can be done at the Delta table level."* Partitioning
is a Delta-layer decision only; there is no DAX or model-level equivalent.

---

## 6. Liquid Clustering / Z-Order

> "Liquid Clustering is the recommended approach for data organization."

```sql
CREATE TABLE schema_name.table_name (id INT, category STRING, created_date DATE)
CLUSTER BY (category)
```

Use Z-Order when the table is already partitioned (Liquid Clustering doesn't
work with partitioned tables) or when queries filter on 2+ columns together.

⚠️ How much either helps **Direct Lake specifically** is unverified — Direct
Lake *"doesn't use delta\Parquet statistics for row group\file skipping to
optimize data loading,"* so any benefit is indirect (better data locality →
better RLE compression → faster transcoding), not file/row-group skipping.
Treat this as speculative, not a documented win.

---

## 7. Column encoding and sort order

- Prefer **integer surrogate keys** over strings/GUIDs everywhere — better
  dictionary compression and cheaper join-index builds.
- **Low-cardinality columns compress best** under RLE/dictionary encoding;
  high-cardinality string columns compress worst and dominate the
  cold-load/dictionary-merge cost.
- Bucket/band columns (e.g. an age band) belong upstream as a real low-
  cardinality column — see `references/anti-patterns.md` §1 for the worked
  example. A 3-value column gets near-perfect RLE compression.

---

## 8. Gold-layer target checklist

| Setting | Direct Lake target |
|---|---|
| V-Order | **Required** |
| Target file size | 400 MB – 1 GB |
| Row group size | 8M+ rows (floor 1M) |
| Liquid Clustering | Required for optimal file skipping |
| Optimize-write | Required for consistent file sizes |
| Scheduled `OPTIMIZE` | Aggressive (but batched — see tradeoff above) |
| Auto-compaction | Enabled |
| Deletion vectors | Minimize via regular compaction |

*"Bronze tables should not be served directly to SQL analytics endpoint or
Power BI Direct Lake consumers."* Only gold-layer, purpose-built tables should
back Direct Lake semantic model tables.

It is explicitly fine to duplicate data for this purpose: *"It's acceptable
to maintain multiple copies of tables optimized for different consumption
patterns... Storage is inexpensive relative to compute."* Don't force one
physical table to serve both a Spark ETL job and a Direct Lake report if their
optimal layouts conflict.

---

## 9. Guardrails per SKU

Breaching any per-query guardrail on the **SQL** flavor falls back to
DirectQuery (if enabled) with a warning; on **OneLake** it hard-fails —
*"refresh fails and the model cannot be queried until the Delta tables are
optimized to fall within guardrail limits."* Max model size on disk is
evaluated at the model level and affects all queries; every other guardrail
here is evaluated per query.

| Fabric SKU | Parquet files/table | Row groups/table | Rows/table (M) | Max model size on disk (GB) | Max memory (GB) |
|---|---|---|---|---|---|
| F2 / F4 / F8 | 1,000 | 1,000 | 300 | 10 | 3 |
| F16 | 1,000 | 1,000 | 300 | 20 | 5 |
| F32 | 1,000 | 1,000 | 300 | 40 | 10 |
| F64/FT1/P1 | 5,000 | 5,000 | 1,500 | Unlimited | 25 |
| F128/P2 | 5,000 | 5,000 | 3,000 | Unlimited | 50 |
| F256/P3 | 5,000 | 5,000 | 6,000 | Unlimited | 100 |
| F512/P4 | 10,000 | 10,000 | 12,000 | Unlimited | 200 |
| F1024/P5 – F8192 | 10,000 | 10,000 | 24,000 | Unlimited | 400 |

Get the live thresholds programmatically rather than hardcoding this table:

```python
import sempy_labs as labs
sku = labs.get_sku_size(workspace=None)
guardrails = labs.get_directlake_guardrails_for_sku(sku)
```

*"Max Memory* represents the upper memory resource limit for how much data
can be paged in. For this reason, it's not a guardrail; however, it can have a
performance impact if the amount of data is large enough to cause excessive
paging"* — a column-greedy measure on a small SKU can thrash: load → evict →
reload on the next query. This is the strongest argument for column-lean
measures on constrained capacities, independent of the guardrail table above.

Also: *"Framing can fail if a Delta table exceeds the Fabric capacity
guardrails, such as when a Delta table has more than 10,000 parquet files."*
