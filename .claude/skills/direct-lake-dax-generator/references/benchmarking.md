# Benchmarking a Direct Lake DAX Rewrite Honestly

A rewrite that looks faster on a single hot-cache run may be a regression for
real users. This file is the protocol for proving a rewrite actually helped,
plus the toolkit for verifying what it changed and whether it fell back.

---

## 1. Residency vocabulary

| State | Definition |
|---|---|
| **Cold** | *"VertiPaq store is empty. All data required to answer a DAX query must be loaded from Delta tables."* |
| **Semiwarm** | *"Direct Lake only drops those column segments during framing that belong to removed row groups... A Direct Lake semantic model can also go into semiwarm state under memory pressure when it must unload segments and join indexes."* |
| **Warm** | *"The column data required to answer a DAX query is already fully loaded into memory."* |
| **Hot** | *"The column data is already fully loaded into memory, VertiScan caches are populated, and the DAX queries hit the caches."* |

*"When Direct Lake loads dictionaries, column segments, and join indexes, it
reaches the warm state with query performance that's on par with import
mode."* Warm Direct Lake ≈ Import — the only states worth benchmarking
Direct-Lake-specifically are cold and semiwarm.

---

## 2. Framing and transcoding, briefly

Framing is what happens on refresh: *"Framing gives model owners point-in-time
control over what data loads into the semantic model... it's a low-cost
operation where the semantic model analyzes the metadata of the latest
version of the Delta Lake tables and updates to reference the latest Parquet
files in OneLake."* Direct Lake tables serve data as of the **most recent
successful framing**, not necessarily the current Delta state.

**Incremental framing** means a refresh does not necessarily produce a cold
model: *"The semantic model analyzes the Delta log of each Delta table during
framing to drop only the affected column segments and to reload newly added
data during transcoding. An important optimization is that dictionaries
usually aren't dropped when incremental framing takes effect... In the ideal
case, when a Delta table receives no updates, no reload is necessary for
columns already resident in memory."*

## 3. The trap: "just do a full refresh" no longer guarantees cold

Because of incremental framing, a plain full refresh may leave columns
resident if the underlying Delta tables didn't change enough to evict them.
**Do not benchmark "cold" off a bare refresh.** The correct sequence is
`clearValues` **then** `full`:

```python
%pip install semantic-link-labs
```
```python
import sempy_labs as labs

WorkspaceName = "Insert Workspace Name Here"
SemanticModelName = "Insert Semantic Model Name Here"

# Step 1: clearValues -- forces all data out
labs.refresh_semantic_model(dataset=SemanticModelName, workspace=WorkspaceName, refresh_type="clearValues")

# Step 2: full -- reframes against the latest Delta commit
labs.refresh_semantic_model(dataset=SemanticModelName, workspace=WorkspaceName, refresh_type="full")
```

XMLA equivalent: *"You can also induce the cold state by sending a
`processClear` followed by a `processFull` XMLA command to the model. The
`ProcessClear` command removes all data and the association with the framed
Delta table version. The `ProcessFull` XMLA command performs framing to bind
the model to the latest available Delta commit version."*

Verify the model is actually cold before measuring: in **DAX Studio's Model
Metrics**, with the `ResidentOnly` Direct Lake Behaviour setting, confirm no
data columns show **Temperature** or **Last Accessed** values.

---

## 4. Benchmark all four states, not one

| Test | Setup | What it tells you |
|---|---|---|
| **Cold** | `clearValues` + `full` refresh, then Clear Cache in DAX Studio, run query once | Worst case: first user after a refresh or after eviction. Dominated by transcoding + dictionary merge + join-index build. |
| **Warm, cold VertiPaq cache** | Immediately after the cold run, Clear Cache in DAX Studio (do **not** refresh), run again | Pure DAX/storage-engine cost with data resident. **This is the number to compare against Import mode**, and the number a DAX rewrite actually moves. |
| **Hot** | Run again without clearing cache | Best case; useful only for cache-hit ratios. |
| **Semiwarm** | Update the Delta table, frame, then query | Realistic steady state for a model behind an active pipeline. Reveals whether the update pattern is destructive (see `delta-layout.md` §4). |

### Two traps to call out explicitly

1. **Chasing a phantom regression.** A rewrite that reduces column count will
   look *slower* if you measure the new version warm and the old version
   cold, or vice versa. **Always compare like-for-like states.**
2. **Declaring victory on a hot cache.** A rewrite that halves hot time but
   doubles the column set is a *regression* for real users, who mostly hit
   cold/semiwarm after each framing. Report both cold and warm numbers, never
   just one.

Cold is not a corner case in production either: *"Due to unforeseen demand
for compute and memory resources, a semantic model might reload onto another
Fabric cluster node in cold state."*

---

## 5. `DirectLakeBehavior = DirectLakeOnly` — fallback-proofing *and* a real perf fix

SQL-endpoint flavor only (Direct Lake on OneLake already runs exclusively
`DirectLakeOnly`).

| Value | Behavior |
|---|---|
| **Automatic** (default) | *"If conditions aren't met, the query silently falls back to DirectQuery mode. Reports continue to work, but performance might be slower. Use this mode in production to preserve functionality for your users."* |
| **DirectLakeOnly** | *"If conditions aren't met, the query fails with an error. Use this mode during development to identify and resolve errors."* |
| **DirectQueryOnly** | *"The query always uses DirectQuery mode. Use this mode during development to measure fallback performance."* |

```csharp
// Disable fallback to DirectQuery mode.
database.Model.DirectLakeBehavior = DirectLakeBehavior.DirectLakeOnly;
database.Model.SaveChanges();
```

This is not only a dev-time fallback trap — it removes a real cost even when
fallback never fires: *"fallback relies on hybrid query plans to support both
DirectQuery and VertiScan with some tradeoffs on performance even when Direct
Lake doesn't need to fall back. If possible, disable DirectQuery fallback to
avoid hybrid query plans."* Set it to `DirectLakeOnly` in dev both to catch
regressions early and because a clean pass is itself evidence the hybrid-plan
tax isn't being paid.

---

## 6. Verification toolkit

### 6.1 DAX INFO functions

```dax
-- Which tables are on Direct Lake vs falling back, and why?
EVALUATE TABLETRAITS()

-- What does this measure/query actually depend on? (columns, relationships, measures)
EVALUATE INFO.CALCDEPENDENCY()

-- Column-level residency: check DICTIONARY_ISRESIDENT
EVALUATE INFO.STORAGETABLECOLUMNS()

-- Segment-level detail (row-group-driven segment counts, sizes)
EVALUATE INFO.STORAGETABLECOLUMNSEGMENTS()
```

- `TABLETRAITS()`: *"The `[DirectLakeFallbackInfo]` column shows the fallback
  reason for each table. A value of `None` means the table is using Direct
  Lake mode."*
- `INFO.CALCDEPENDENCY()` is the modern form of the legacy
  `DISCOVER_CALC_DEPENDENCIES` DMV — this is the column-count auditor: run it
  on old and new measure versions and report `C`/`R` for each.
- `INFO.STORAGETABLECOLUMNS()` exposes **`DICTIONARY_ISRESIDENT`** — the
  direct answer to "is this column actually in memory right now?" Use it to
  settle undocumented questions (e.g. whether an untaken `SWITCH` branch's
  column loaded, or whether a dynamic-format-string column joined the
  residency set) rather than asserting from the static dependency list alone.

MS Learn's documented procedure for checking whether an update broke
incremental framing:

> "1. Query your Direct Lake semantic model to ensure it's in warm or hot
> state. 2. Update the Delta table you want to investigate and refresh the
> Direct Lake semantic model to perform framing. 3. Run a DAX query to
> retrieve column segment information by using the
> `INFO.STORAGETABLECOLUMNSEGMENTS()` function... The segments aren't
> resident in memory. This condition indicates a true cold state. If the
> model was warm before framing, this condition means that the Delta table
> was updated using a destructive data loading pattern, making it impossible
> to use incremental framing."

### 6.2 Column-loading ground truth (empirical, Chris Webb)

| Query | Columns loaded |
|---|---|
| Simple row count | **None** — `RowNumber` is always resident |
| Group by `Order_Status` | Only `Order_Status` |
| Group by `Customer_Name` (cross-table) | `Customer_Name` **plus both `CustomerID` columns** bridging Customer↔Sales |
| Measure `SUM(Sales_Amount)` | `Sales_Amount` |
| Measure filtering products by category | `Category` **plus all bridging foreign keys** |

Load-cost-neutral finding to hold onto: *"Different DAX approaches (like
`FILTER()` vs. direct column filters) load identical columns for additive
measures, though the underlying query plans may differ."* Never claim such a
rewrite changed column residency — it changes the query plan (a real,
Import-equivalent FE/SE concern), not the acquisition cost. State precisely
which of the two costs a rewrite improved.

### 6.3 Proving no fallback

1. `DirectLakeBehavior = DirectLakeOnly` in dev — a query that succeeds is
   proof the model didn't need to fall back.
2. `EVALUATE TABLETRAITS()` — confirm `DirectLakeFallbackInfo = None` for
   every table touched.
3. **Performance Analyzer** — *"If the semantic model falls back to
   DirectQuery mode to process the visual's DAX query, you see a Direct
   query performance metric."* Its absence is evidence of no fallback.
4. **SQL Server Profiler** (via SSMS), Query Processing events:
   - `DirectQuery_Begin` / `DirectQuery_End` — presence suggests fallback,
     **but**: *"note that the presence of EngineEdition queries and possibly
     queries to check Object-Level Security (OLS) do not represent a
     fallback because the engine always uses DirectQuery mode for these
     non-query processing related checks."* Don't mistake these for a real
     fallback.
   - `VertiPaq_SE_Query_Begin` / `_Cache_Match` / `_Cache_Miss` / `_End` —
     *"VertiPaq storage engine (SE) events in Direct Lake mode are the same
     as for import mode."* Use these for the warm-state SE/FE breakdown.
5. `DirectQueryOnly` mode — forces fallback so you can measure what you'd
   lose if it fired, giving a worst-case comparison point.

### 6.4 `sempy_labs.directlake` helper functions

| Function | Purpose |
|---|---|
| `show_unsupported_direct_lake_objects(dataset, workspace=None)` | *"Returns a list of a semantic model's objects which are not supported by Direct Lake based on official documentation."* Run this as a lint step before benchmarking — an unsupported object invalidates the comparison. |
| `check_fallback_reason(dataset, workspace=None)` | *"Shows the reason a table in a Direct Lake semantic model would fallback to DirectQuery."* |
| `warm_direct_lake_cache_isresident(dataset, workspace=None)` | *"Refreshes a semantic model and restores previously cached columns to memory."* |
| `warm_direct_lake_cache_perspective(dataset, perspective, add_dependencies=False, workspace=None)` | *"Warms the cache of a Direct Lake semantic model by running a simple DAX query against the columns in a perspective."* The canonical pre-warming pattern: define a perspective with exactly the hot columns and warm it deliberately. |
| `get_direct_lake_guardrails()` / `get_directlake_guardrails_for_sku(sku_size)` | Guardrail thresholds, per SKU. |
| `get_sku_size(workspace=None)` | Which SKU the model runs on. |
| `direct_lake_schema_compare` / `direct_lake_schema_sync` | Detect schema drift between lakehouse and model (a cause of the "table doesn't exist" fallback). |
| `list_direct_lake_model_calc_tables(dataset, workspace=None)` | Find leftover calculated tables from migrated models. |
| `get_direct_lake_sources(dataset, workspace=None)` | Which lakehouse/warehouse the model binds to — use this to detect the flavor (OneLake vs SQL). |
| `delta_analyzer(table_name)` | Row groups / Parquet files / min-max-avg rows per row group / VOrder flag / total size — the layout half of the benchmark. |
| `get_delta_table_history(table_name)` | Operation + operation metrics per version — proves a destructive vs incremental update pattern. |
| `refresh_semantic_model(dataset, workspace, refresh_type="clearValues"\|"full")` | Cold-benchmark setup (see §3). |

Delta Analyzer usage:

```python
import sempy_labs as labs
from IPython.display import HTML, clear_output

table_name = "<Provide your table name>"
df = spark.read.format("delta").load(f"Tables/{table_name}")
da_results = labs.delta_analyzer(table_name)
clear_output()
df1 = da_results['Summary'].iloc[0]
html_table = "<table border='1'><tr><th>Column Name</th><th>{table_name}</th></tr>"
for column in da_results['Summary'].columns:
    html_table += f"<tr><td>{column}</td><td>{df1[column]}</td></tr>"
html_table += "</table>"
display(HTML(html_table))
```

### 6.5 DAX Studio / Performance Analyzer for a fair run

- **DAX Studio Server Timings** — same FE/SE breakdown as Import mode; use it
  for the warm-state comparison between old and new measure.
- **DAX Studio Model Metrics** with `ResidentOnly` — confirm cold state before
  a cold run (no Temperature / Last Accessed values on the columns involved).
- **Clear Cache** button — clears the VertiPaq cache without reframing; this
  is how you get from cold → "warm, cold cache" without re-triggering a
  refresh.
- **Performance Analyzer** (Power BI Desktop/Service) — records the visual's
  DAX query duration and flags a "Direct query" metric on fallback; run it
  once per cache state per version to build the comparison table.

---

## 7. Reporting a rewrite

Always report, for old and new versions:

```
C (columns)  R (relationships)  H (high-card/string columns)
Cold ms   (clearValues+full, then Clear Cache, single run)
Warm ms   (Clear Cache only, data resident)
```

Plus: which of the two costs the rewrite moved (acquisition vs. query plan),
and which of the claims backing the rewrite are heuristic and still
unmeasured. Never claim a win from a single hot-cache run.

## 8. Pre-flight checklist

```
[ ] Model flavor identified: Direct Lake on OneLake vs on SQL endpoint
[ ] show_unsupported_direct_lake_objects() returns empty
[ ] EVALUATE TABLETRAITS() -> DirectLakeFallbackInfo = None for all tables
[ ] DirectLakeBehavior = DirectLakeOnly in dev; query succeeds
[ ] INFO.CALCDEPENDENCY(): column count of NEW measure <= column count of OLD
[ ] No new high-cardinality or string column entered the dependency set
[ ] Benchmarked cold (clearValues+full) AND warm (clear cache only), both versions
[ ] delta_analyzer: VOrder=True, row groups >= 1M rows, file count within guardrail
[ ] get_delta_table_history: no 'Overwrite' mode on the incremental path
```
