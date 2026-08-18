# Remediation

## MS-documented "Fix common fallback causes" (verbatim)

| Fallback cause | How to fix |
|---|---|
| Table isn't framed | Refresh the semantic model to frame the tables. After adding tables programmatically via TOM or TMSL, always refresh before querying. |
| Table is based on a SQL view | Materialize the view as a delta table, or accept DirectQuery performance for that table. |
| Table doesn't exist | Verify the delta table exists in the lakehouse or warehouse. Check for schema drift or deleted tables. |
| Transient error | Retry the query. If persistent, check capacity health and refresh the semantic model. |
| OLS defined at SQL endpoint | Move object-level security to the semantic model, or accept DirectQuery fallback. |
| RLS or DDM defined at SQL endpoint | Move row-level security to the semantic model, or accept DirectQuery fallback. |
| Delta table exceeds guardrails | Run `OPTIMIZE` and `VACUUM` on the delta table to reduce parquet files and row groups. If the table still exceeds limits, upgrade to a higher Fabric SKU. |
| Capacity under memory pressure | Reduce concurrent workloads, optimize other models, or upgrade the capacity SKU. |

## Additional remediations

| Problem | Fix |
|---|---|
| Calculated columns on DL tables | Move the expression **upstream**: compute it in the Delta table (Spark/notebook, T-SQL DML in a warehouse, dataflow/pipeline) so it becomes a physical column. Alternatively express it as a **measure**, or (DL/OneLake only) use a calculated table in preview. |
| Calculated tables on DL tables | Materialize as a Delta table upstream. The `sempy_labs` migration path explicitly "converts calculated tables to Delta tables". On DL/OneLake, preview calculated tables are an option. |
| Non-materialized SQL view | Replace with a **physical Delta table** (CTAS/Spark write) or a **lakehouse materialized view** (which produces Delta tables). On DL/OneLake, views can only be brought in as Import/DirectQuery composite tables. |
| SQL endpoint RLS / CLS / OLS / DDM | Preferred: move the rules to **OneLake security** (enforced across all engines) and switch to **Direct Lake on OneLake**. Second: implement them as **semantic model RLS/OLS** and bind the model to a **fixed-identity** cloud connection with SSO disabled. |
| Too many Parquet files / row groups | `OPTIMIZE` (with V-Order) regularly, then `VACUUM`. Prefer **append-only** ingestion; avoid `Overwrite`. Partition on a **low-cardinality** column (<200 distinct) to localize deletes and OPTIMIZE. Aim for row groups of 1M–16M and file count aligned to capacity core count. |
| Row count over guardrail | Reduce grain, archive history, split the table, or **upgrade SKU**. F2–F32 all cap at 300M rows per table — the jump to 1.5B needs **F64**. |
| Model size over disk guardrail | Drop unused columns (Direct Lake loads whole columns; every unused column costs), reduce cardinality, use integer keys instead of strings — or move to **F64+** where disk size is Unlimited. |
| Poor transcoding (plain-encoded Parquet) | Rewrite the table with **V-Order** enabled so RLE/Bit-Packing applies. |
| Cold-state slowness after refresh | Preserve incremental framing (non-destructive updates); warm the cache with `warm_direct_lake_cache_isresident()` / `warm_direct_lake_cache_perspective()` after refresh. |
| `VACUUM` broke queries | Ensure the Delta version referenced by the last framing is retained (default 7-day retention) and re-frame before/after vacuuming. |
| Relationship cardinality issues | Make the one-side truly unique upstream (dedupe/aggregate in the Delta table); align related columns to the **same data type** (integer surrogate keys preferred). |
| Unsupported types (binary, GUID, Delta complex, `NaN`, strings > 32,764) | Convert upstream to string or a supported scalar type; truncate or split over-long strings; cleanse non-numeric floats before writing. |
| Excel/MDX limitations | Replace user-defined hierarchies on DL tables with flattened attributes, or keep dimension tables in **Import** mode within a DL/OneLake composite model (Import-table hierarchies work). |
| Composite need on DL/SQL | Migrate to **Direct Lake on OneLake** (native composite), or build a composite model on top of the published DL model in Power BI Desktop. |
| Duplicate `entityName` (two model tables from one source table) | Remove the duplicate table, or model it as a role-playing dimension via relationships/USERELATIONSHIP instead of a second partition on the same source table. |
| Auto date/time needed on DL/SQL | Disable auto date/time and use a physical date dimension Delta table, or move to DL/OneLake where it is supported. |
| Gateway / cross-region / My Workspace / SP profiles | Use a cloud connection, colocate model and source in the same region, move the model into a proper workspace, and authenticate without service principal profiles. |
| Bi-di relationships with OneLake security RLS (DL/OneLake) | Set `crossFilteringBehavior` to single direction and push the cross-filtering need into a measure or a bridge design. |
| Fallback exists at all | Set `DirectLakeBehavior = DirectLakeOnly` in dev to surface everything; prefer **Direct Lake on OneLake** for new models (no fallback, no hybrid query plans, more efficient plans). |
| AutoSync appears stalled | Check for a prior non-recoverable refresh error — Power BI suspends automatic updates until a successful on-demand refresh, so run one manually. |

## Sequencing advice

1. Fix hard errors / refresh failures first — the model is unusable or wrong.
2. Then eliminate silent-fallback causes, cheapest first: framing, missing
   tables, views, `OPTIMIZE`/`VACUUM`.
3. Then move security rules off the SQL endpoint (biggest structural win, and
   the path to DL/OneLake).
4. Only then consider a SKU upgrade — it is the fix of last resort for guardrail
   breaches per the MS fix table.
5. Finally, set `DirectLakeOnly` in dev and re-run the audit to confirm nothing
   is left hiding behind `Automatic`.
