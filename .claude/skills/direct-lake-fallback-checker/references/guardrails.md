# Guardrails per Fabric SKU

Source: `direct-lake-overview` (ms.date 2026-06-15), verbatim. Values have changed
between releases — if a number is decision-critical, verify against the current
doc for the user's tenant.

| Fabric SKU | Parquet files per table | Row groups per table | Rows per table (millions) | Max model size on disk/OneLake (GB) | Max memory (GB)¹ |
|---|---|---|---|---|---|
| F2 | 1,000 | 1,000 | 300 | 10 | 3 |
| F4 | 1,000 | 1,000 | 300 | 10 | 3 |
| F8 | 1,000 | 1,000 | 300 | 10 | 3 |
| F16 | 1,000 | 1,000 | 300 | 20 | 5 |
| F32 | 1,000 | 1,000 | 300 | 40 | 10 |
| F64 / FT1 / P1 | 5,000 | 5,000 | 1,500 | Unlimited | 25 |
| F128 / P2 | 5,000 | 5,000 | 3,000 | Unlimited | 50 |
| F256 / P3 | 5,000 | 5,000 | 6,000 | Unlimited | 100 |
| F512 / P4 | 10,000 | 10,000 | 12,000 | Unlimited | 200 |
| F1024 / P5 | 10,000 | 10,000 | 24,000 | Unlimited | 400 |
| F2048 | 10,000 | 10,000 | 24,000 | Unlimited | 400 |
| F4096 | 10,000 | 10,000 | 24,000 | Unlimited | 400 |
| F8192 | 10,000 | 10,000 | 24,000 | Unlimited | 400 |

¹ Max Memory is the upper limit for how much data can be paged in. **It is not a
guardrail** — exceeding it causes excessive paging (slowness), not fallback.
Report it as a performance finding, never as a fallback cause.

## Evaluation scope — docs conflict, report both

Verbatim: *"The Max model size on disk/OneLake guardrail is evaluated at the
model level and affects all queries. All other guardrails presented in the table
are evaluated **per query**."*

Verbatim elsewhere: *"A single table that exceeds any guardrail limit prevents
Direct Lake mode for the entire model."*

Practical reading: the *table* limits are checked per query against the tables
that query touches. Surface the ambiguity rather than asserting one reading.

Also applicable and not covered by this table: **Capacity unit** limits and
**Max memory per query** limits (Power BI "Capacities and SKUs").

## Other hard numeric limits

| Limit | Value |
|---|---|
| Max string column value length | **32,764 Unicode characters** |
| Recommended row group size | **1M – 16M rows** (Fabric may use larger for big compressible tables; row groups "significantly under 1 million rows" cause performance problems) |
| Recommended partition column cardinality | **< 100–200 distinct values** |
| Segments per column | equals total **row groups** across the Delta table's current Parquet files (1:1) |
| Min `compatibilityLevel` for XMLA tools | **1604** |

## Guardrail-breach messages (observed; Chris Webb, 2025-09-07)

Use these to recognize a breach from a message the user pastes.

- **DL/SQL, under the top SKU:** refresh **succeeds with warning** — *"We noticed
  that the source Delta tables exceed the resource limits of the Premium or
  Fabric capacity requiring queries to fallback to DirectQuery mode."*
- **DL/SQL beyond the largest SKU's limits:** refresh **fails** — *"An error
  occurred while processing the semantic model"* with detail about Delta table
  framing failure / excessive Parquet files.
- **DL/OneLake exceeding guardrails:** *"Something went wrong connecting to this
  item"*; model cannot be queried.
- **Framing itself can fail:** docs note *"Framing can fail if a Delta table
  exceeds the Fabric capacity guardrails, such as when a Delta table has more
  than 10,000 parquet files."*

## How to measure current usage

```python
import sempy_labs as labs
from sempy_labs.directlake import (
    get_sku_size, get_directlake_guardrails_for_sku, get_direct_lake_guardrails)

sku   = get_sku_size(workspace=ws)                 # workspace capacity SKU tier
guard = get_directlake_guardrails_for_sku(sku)     # limits for that SKU
all_g = get_direct_lake_guardrails()               # full SKU guardrail table

labs.delta_analyzer("fact_sales")
# Summary frame: Row count, Row groups, Parquet files,
#                Max/Min/Avg rows per row group, VOrder enabled, Total size, Timestamp

labs.get_delta_table_history("fact_sales")
# Version / Operation / Operation Parameters / Operation Metrics
# (numAddedFiles, numRemovedFiles, numCopiedRows, numDeletionVectorsAdded, …)
```

Standalone Delta Analyzer notebook:
`github.com/microsoft/Analysis-Services/tree/master/DeltaAnalyzer`

`TABLETRAITS()` also reports *which* guardrail(s) are violated (file count /
row-group count / row count), and can report several simultaneously.

## Threshold checklist

1. Delta Analyzer `Parquet files` vs SKU **Parquet files per table**.
2. Delta Analyzer `Row groups` vs SKU **Row groups per table**.
3. Delta Analyzer `Row count` vs SKU **Rows per table** (x 1e6).
4. Sum of Delta table sizes vs SKU **Max model size on disk/OneLake** (finite
   only on F2–F32).
5. `Avg rows per row group` within **1M–16M**; flag `Min rows per row group`
   far below 1M.
6. `VOrder enabled` must be `True`.
7. Partition column distinct count **< 200**.
8. Max string length in any string column <= **32,764**.
9. Estimated model memory vs SKU **Max Memory** — performance warning, not
   fallback.
