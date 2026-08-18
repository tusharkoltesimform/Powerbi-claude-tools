# Diagnostics

## Which tool answers which question

| Question | Tool |
|---|---|
| Is each table in Direct Lake mode right now, and why not? | `EVALUATE TABLETRAITS()` |
| What is the coded fallback reason (enum 0–6)? | `$SYSTEM.TMSCHEMA_DELTA_TABLE_METADATA_STORAGES` / `INFO.DELTATABLEMETADATASTORAGES()` |
| Which guardrail is breached? | `TABLETRAITS()` or Delta Analyzer — **not** the DMV (its enum has no guardrail value) |
| Is a specific visual falling back? | Power BI Desktop Performance Analyzer |
| Did a given query fall back? | Profiler / DAX Studio `DirectQuery_Begin` / `_End`, after filtering EngineEdition and OLS-check statements |
| Are columns resident (cold vs warm)? | `INFO.STORAGETABLECOLUMNSEGMENTS()` -> `IsResident` |
| Are partitions really Direct Lake? | `$SYSTEM.TMSCHEMA_PARTITIONS` -> `mode` |
| Model objects unsupported by Direct Lake? | `sempy_labs.directlake.show_unsupported_direct_lake_objects()` |
| Schema drift / missing table / type mismatch? | `sempy_labs.directlake.direct_lake_schema_compare()` |
| Historical fallback across a workspace | Workspace Monitoring `SemanticModelLogs` (KQL) — event names partly unverified, see below |

## `TABLETRAITS()` — first-line check

```dax
EVALUATE TABLETRAITS()
```

- Column **`[DirectLakeFallbackInfo]`** shows the fallback reason **per table**.
- Value **`None`** = the table is using Direct Lake mode.
- Reports which guardrail(s) are violated (file count / row-group count / row
  count), possibly several at once.
- A complete published enumeration of `DirectLakeFallbackInfo` string values was
  not found — only `None` is documented. **Read and report whatever string is
  returned; do not match against a fixed list.**

## DMV with the fully known enum

```sql
SELECT [TableName] AS [Table Name], [FallbackReason] AS [FallbackReasonID]
FROM $SYSTEM.TMSCHEMA_DELTA_TABLE_METADATA_STORAGES
```

Enum, verbatim from `sempy_labs/directlake/_dl_helper.py` (main branch):

| FallbackReasonID | Meaning |
|---|---|
| 0 | No reason for fallback |
| 1 | This table is not framed |
| 2 | This object is a view in the lakehouse |
| 3 | The table does not exist in the lakehouse |
| 4 | Transient error |
| 5 | Using OLS will result in fallback to DQ |
| 6 | Using RLS will result in fallback to DQ |

Notes:
- This enum has **no guardrail-breach value**. Guardrail breaches must be found
  via `TABLETRAITS()` or Delta Analyzer.
- Also runnable as the DAX info function `INFO.DELTATABLEMETADATASTORAGES()`
  (community-reported spelling `info.DELTATABLEMETADATASTORAGES()`).
- Do **not** conflate with the "0=Automatic, 1=DirectLake, 2=DirectQuery" mapping
  seen in some community posts — that describes the `DirectLakeBehavior` column
  of a different rowset, not `FallbackReason`.

## Other DMVs / DAX info functions

| Query | What it gives |
|---|---|
| `INFO.STORAGETABLECOLUMNSEGMENTS()` (wraps `$SYSTEM.DISCOVER_STORAGE_TABLE_COLUMN_SEGMENTS`) | Segment count per column + **`IsResident`** => memory residency, incremental-framing effectiveness, cold-state proof |
| `$SYSTEM.DISCOVER_STORAGE_TABLE_COLUMN_SEGMENTS` | same, raw |
| `$SYSTEM.DISCOVER_SESSIONS`, `$SYSTEM.DISCOVER_COMMANDS` | live query/session inspection |
| `$SYSTEM.TMSCHEMA_PARTITIONS` | partition `mode` — confirm `directLake` |

Live-model query set:

```dax
EVALUATE TABLETRAITS()                       -- per-table fallback reason; None == good
EVALUATE INFO.STORAGETABLECOLUMNSEGMENTS()   -- segment count + IsResident
EVALUATE INFO.DELTATABLEMETADATASTORAGES()   -- FallbackReason enum 0-6
```

```sql
SELECT [TableName], [FallbackReason] FROM $SYSTEM.TMSCHEMA_DELTA_TABLE_METADATA_STORAGES
SELECT * FROM $SYSTEM.TMSCHEMA_PARTITIONS
SELECT * FROM $SYSTEM.DISCOVER_STORAGE_TABLE_COLUMN_SEGMENTS
```

## SQL Server Profiler / DAX Studio trace events

Trace category **Query Processing**; select:

| Event | Interpretation |
|---|---|
| `DirectQuery_Begin` / `DirectQuery_End` | Verbatim: *"If DirectQuery Begin/End events appear in the trace, the semantic model **might** have fallen back to DirectQuery mode. However, note that the presence of **EngineEdition** queries and possibly queries to check **Object-Level Security (OLS)** do not represent a fallback because the engine always uses DirectQuery mode for these non-query processing related checks."* => **filter out EngineEdition / OLS-check statements before concluding fallback.** |
| `VertiPaq_SE_Query_Begin` / `_End` / `_Cache_Match` / `_Cache_Miss` | VertiPaq SE events; presence indicates Direct Lake (as in import mode). `Cache_Miss` vs `Match` distinguishes cold/warm from hot. |

`queryResult` and `DirectQueryRequest` are **not** verifiable event names in MS
docs — the documented names are `DirectQuery_Begin` / `DirectQuery_End`. Do not
instruct users to look for the former.

## Performance Analyzer (Power BI Desktop)

Expand a visual's timings. A **"Direct query"** metric row means the model fell
back to DirectQuery for that visual's DAX query. Absence of that row = processed
in Direct Lake mode. Quickest smoke test.

## Workspace Monitoring / Log Analytics (KQL)

Table: **`SemanticModelLogs`** in the workspace's Eventhouse KQL DB.

Verified schema columns most relevant here: `Timestamp, OperationName,
OperationDetailName, EventText, DurationMs, CpuTimeMs, Status, StatusCode, Level,
DatasetMode, ItemName, ItemId, ItemKind, ExecutingUser, ApplicationName,
ApplicationContext, OperationId (= XmlaRequestId), CorrelationId, XmlaSessionId,
ReplicaId, WorkspaceName, CapacityId`.

- `DatasetMode` is documented as **Import, DirectQuery, or Composite** — there is
  no documented "DirectLake" value. Do not use it to detect Direct Lake.
- Docs state the logs let you *"analyze query performance and trends, including
  external DirectQuery operations."*
- Pattern: correlate on `OperationId`, find `OperationName == "QueryEnd"` for the
  DAX text, and look for DirectQuery-family events in the same `OperationId`.
- The exact `OperationName` string for DirectQuery events (e.g. `"DirectQueryEnd"`)
  is **not confirmed** in MS docs. Verify against the user's own Eventhouse
  before relying on it. Event/schema reference:
  `/power-bi/transform-model/log-analytics/desktop-log-analytics-configure#events-and-schema`.

Illustrative KQL — structure verified, event-name predicate is not:

```kql
SemanticModelLogs
| where Timestamp > ago(1d) and ItemKind == "SemanticModel" and ItemName == "<model>"
| where OperationName startswith "DirectQuery"          // verify exact value in your tenant
| summarize Events=count(), Cpu=sum(CpuTimeMs), Dur=sum(DurationMs) by OperationId, ItemName
| join kind=leftouter (
    SemanticModelLogs | where OperationName == "QueryEnd" | project OperationId, DaxText=EventText
) on OperationId
```

## Semantic Link Labs (`sempy_labs`)

Install: `%pip install semantic-link-labs`

Diagnostics / fallback:
- `sempy_labs.directlake.check_fallback_reason(dataset, workspace=None)` — DataFrame of tables + `FallbackReasonID` + `Fallback Reason Detail`. Raises if the model isn't Direct Lake.
- `sempy_labs.directlake.show_unsupported_direct_lake_objects()` — model objects incompatible with Direct Lake (calculated columns/tables etc.).
- `sempy_labs.directlake.direct_lake_schema_compare()` — validates table/column mappings between model and lakehouse (missing tables, type mismatches).
- `sempy_labs.directlake.direct_lake_schema_sync()` — syncs schema differences; can add/remove columns.

Guardrails / SKU: `get_direct_lake_guardrails()`, `get_directlake_guardrails_for_sku()`, `get_sku_size()`.

Delta table analysis: `sempy_labs.delta_analyzer(table_name)`, `sempy_labs.get_delta_table_history(table_name)`.

Cache / model ops: `warm_direct_lake_cache_isresident()` (refresh then restore
previously resident columns), `warm_direct_lake_cache_perspective()` (load a
perspective's columns via a DAX query), `get_direct_lake_sources()`,
`update_direct_lake_model_connection()`,
`update_direct_lake_model_lakehouse_connection()`,
`update_direct_lake_partition_entity()`,
`generate_direct_lake_semantic_model()`, `generate_shared_expression()`,
`get_shared_expression()`, `list_direct_lake_model_calc_tables()`,
`set_autosync()`.

Standard audit block:

```python
import sempy_labs as labs
from sempy_labs.directlake import (
    check_fallback_reason, show_unsupported_direct_lake_objects,
    direct_lake_schema_compare, get_directlake_guardrails_for_sku, get_sku_size)

sku   = get_sku_size(workspace=ws)
guard = get_directlake_guardrails_for_sku(sku)
check_fallback_reason(dataset=model, workspace=ws)
show_unsupported_direct_lake_objects(dataset=model, workspace=ws)
direct_lake_schema_compare(dataset=model, workspace=ws)
labs.delta_analyzer("fact_sales")   # rows / row groups / parquet files / VOrder
```

There is **no** documented `sempy_labs` setter for `DirectLakeBehavior` — use the
TOM path below.

## `DirectLakeBehavior`

Applies **only to Direct Lake on SQL endpoints**. Model-level property; fallback
itself is evaluated **per query**.

| Value | Behavior (verbatim) | When to use |
|---|---|---|
| `Automatic` | (Default) If conditions aren't met, the query **silently falls back** to DirectQuery mode. Reports continue to work, but performance might be slower. | Production, to preserve functionality |
| `DirectLakeOnly` | If conditions aren't met, the query **fails with an error**. | **Development — to identify and resolve errors.** The key diagnostic switch: the error message reveals the reason. |
| `DirectQueryOnly` | The query **always** uses DirectQuery mode. | Development — to measure fallback performance as a baseline |

**UI:** Model view -> semantic model **Properties** pane -> **Direct Lake
behavior** dropdown (Automatic / Direct Lake Only / DirectQuery Only).

**TMSL** (model object property):

```json
"directLakeBehavior": "DirectLakeOnly"
```

**TMDL** (model level) — the exact TMDL token casing (`directLakeOnly` vs
`DirectLakeOnly`) is **not confirmed** against an MS doc; verify against a real
TMDL export before baking an exact-string match, and grep case-insensitively for
`directLakeBehavior`:

```tmdl
model Model
	culture: en-US
	directLakeBehavior: directLakeOnly
```

**TOM / C#** (verbatim from MS docs):

```csharp
// Disable fallback to DirectQuery mode.
database.Model.DirectLakeBehavior = DirectLakeBehavior.DirectLakeOnly;
database.Model.SaveChanges();
```

Tabular Editor 2 C# script form:

```csharp
/* Options: DirectLakeBehavior.Automatic | DirectLakeOnly | DirectQueryOnly */
Model.DirectLakeBehavior = DirectLakeBehavior.DirectLakeOnly;
Model.SaveChanges();
```

**Python / Semantic Link (Fabric notebook):**

```python
import sempy.fabric as fabric
import Microsoft.AnalysisServices.Tabular as tom

def change_dl_behavior(workspace, datasetname, dl_behavior="DirectLakeOnly"):
    workspace = workspace or spark.conf.get("trident.artifact.workspace.id")
    tom_server = fabric.create_tom_server(False, workspace)
    tom_database = tom_server.Databases.GetByName(datasetname)
    behavior = None
    if dl_behavior.lower() == "directlakeonly":
        behavior = tom.DirectLakeBehavior.DirectLakeOnly
    elif dl_behavior.lower() == "directqueryonly":
        behavior = tom.DirectLakeBehavior.DirectQueryOnly
    elif dl_behavior.lower() == "automatic":
        behavior = tom.DirectLakeBehavior.Automatic
    tom_database.Model.DirectLakeBehavior = behavior
    tom_database.Model.SaveChanges()
    fabric.refresh_tom_cache(workspace=workspace)
    tom_database.Model.RequestRefresh(tom.RefreshType.Full)
```

API reference: `Model.DirectLakeBehavior Property` —
`/dotnet/api/microsoft.analysisservices.tabular.model.directlakebehavior`.

**Caveat to warn the user about:** after editing the model with an external XMLA
tool, the **web modeling experience becomes unavailable** for that model.
