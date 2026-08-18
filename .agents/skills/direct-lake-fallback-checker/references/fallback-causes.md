# Fallback cause catalogue

## The official "stays in Direct Lake" condition list (Direct Lake on SQL)

Queries stay in Direct Lake mode only when **all** are true (verbatim, *How
Direct Lake works*):

- The semantic model doesn't reference any tables that have SQL **row-level security (RLS)** defined at the SQL analytics endpoint.
- The semantic model doesn't reference any tables that have SQL **dynamic data masking (DDM)** defined at the SQL analytics endpoint.
- The semantic model doesn't reference any tables that have SQL **object-level security (OLS)** defined at the SQL analytics endpoint.
- The semantic model doesn't reference any tables based on **unmaterialized SQL views**.
- **No single table** in the semantic model exceeds guardrail limits: number of Parquet files within limit, number of row groups within limit, number of rows within limit.
- You **refreshed (framed)** the semantic model after you created or modified the underlying Delta tables.

Verbatim: **"A single table that exceeds any guardrail limit prevents Direct Lake
mode for the entire model."** (See SKILL.md Step 5 — this conflicts with the
"evaluated per query" wording elsewhere in the docs; report both.)

## Query-evaluation order (Direct Lake on SQL)

Ordering verbatim from the security-integration doc:

1. Query contains any table/column restricted by **semantic model OLS** => **error** (visuals fail).
2. Query contains any column restricted by **SQL analytics endpoint CLS** (or table denied) => **error**.
   - SSO connection => CLS determined by the report consumer's access level.
   - Fixed identity connection => CLS determined by the fixed identity.
3. Model is Direct Lake on SQL and the query touches a SQL endpoint table that **enforces RLS**, or a **view** is used => **falls back to DirectQuery**.
4. Query **exceeds capacity guardrails** => **falls back to DirectQuery**.
5. Otherwise => satisfied from the in-memory cache.

Verbatim: *"Direct Lake on OneLake does not support fallback to DirectQuery mode.
If any table in the SQL analytics endpoint enforces RLS or the query exceeds the
guardrails of the capacity, an error result is returned (report visuals fail to
render)."*

Verbatim: *"Direct Lake doesn't support SQL analytics endpoint OLS/RLS in
memory… If a query touches a table or column that's restricted by SQL analytics
endpoint OLS or column-level security (CLS), the query returns an error. If a
query references a table that enforces RLS or a view at the SQL analytics
endpoint, the query falls back to DirectQuery. If DirectQuery fallback is
disabled, queries that depend on RLS or views over SQL endpoints fail."*

## Master table — cause -> symptom

"Silent" = default `DirectLakeBehavior = Automatic`, DL/SQL, no user-visible failure.

| # | Cause | DL on SQL (Automatic) | DL on SQL (DirectLakeOnly) | DL on OneLake | Detectable at design time from metadata? |
|---|---|---|---|---|---|
| 1 | SQL endpoint **RLS** on a referenced table | **SILENT fallback** | Hard error | Hard error (query fails) | Partly — needs SQL endpoint inspection, not TMDL |
| 2 | SQL endpoint **DDM** | SILENT fallback | Hard error | n/a (not used) | No — SQL side |
| 3 | SQL endpoint **OLS** | Docs are internally inconsistent: fallback reason enum 5 and the "fix" table say fallback; the security doc says OLS/CLS-restricted objects return an **error**. Treat as "either error or fallback depending on whether the restricted object is actually touched by the query" and report the ambiguity | Hard error | Hard error | No — SQL side |
| 4 | SQL endpoint **CLS** restricting a queried column | **HARD error** (not fallback) | Hard error | n/a | No |
| 5 | **Semantic model OLS** restricting a queried object | HARD error (by design, all modes) | Hard error | Hard error | Yes — `role` blocks in TMDL |
| 6 | Table based on **unmaterialized SQL view** | **SILENT fallback** | Hard error | **Not supported at all** — cannot create a DL/OneLake table on a non-materialized view | Yes — partition `entityName` resolves to a view; also `TABLETRAITS()` / fallback reason 2 |
| 7 | **Parquet files per table** guardrail exceeded | SILENT fallback (refresh succeeds **with warning**) | Hard error | **Refresh FAILS**, model unqueryable | Yes — Delta Analyzer / `delta_analyzer()` |
| 8 | **Row groups per table** guardrail exceeded | SILENT fallback (warning) | Hard error | Refresh fails | Yes |
| 9 | **Rows per table** guardrail exceeded | SILENT fallback (warning) | Hard error | Refresh fails | Yes |
| 10 | **Max model size on disk/OneLake** exceeded (model-level, affects all queries) | SILENT fallback | Hard error | Refresh fails | Yes |
| 11 | Table **not framed** (created via TOM/TMSL, never refreshed) | SILENT fallback | Hard error | "Queries involving unprocessed tables return an error" | Yes — refresh state / fallback reason 1 |
| 12 | Delta **table doesn't exist** (schema drift, dropped table) | SILENT fallback (reason 3) | Hard error | Hard error | Yes — `direct_lake_schema_compare()` |
| 13 | **Transient error** in loading | SILENT fallback (reason 4) | Query fails | Query fails | No |
| 14 | **Memory pressure** / columns can't be paged in | SILENT fallback (documented "typical fallback reason") | Query fails | Query fails / slow paging | Partly — model size vs SKU Max Memory |
| 15 | Lakehouse has OneLake security **and** its SQL endpoint is switched to **SSO/delegated** mode | **SILENT fallback 100% of the time** (verbatim: "Direct Lake on SQL falls back to DirectQuery 100% of the time") | Everything fails | n/a | Partly — needs endpoint access-mode check |
| 16 | **Calculated columns** referencing Direct Lake columns | **Not supported** (metadata/refresh error, not fallback) — both flavors | — | Not supported | Yes — TMDL columns of `type: calculated` |
| 17 | **Calculated tables** referencing Direct Lake tables/columns | Not supported on DL/SQL | — | **Supported (preview)** | Yes |
| 18 | **Calculation groups / what-if parameters / field parameters** | **Supported** in all scenarios (they implicitly create calculated tables but are explicitly allowed) — do NOT flag | Supported | Supported | — |
| 19 | Complex Delta column types; **Binary** and **GUID** semantic types | Not supported (both flavors) — convert to string/other | — | Not supported | Yes — schema compare |
| 20 | **Non-numeric floating point** values (`NaN`, presumably ±Inf) | Not supported (both flavors) | — | Not supported | Data-level only |
| 21 | String column value **> 32,764 Unicode characters** | Not supported (both flavors) | — | Not supported | Data-level (max-length probe) |
| 22 | **Relationship data types don't match** between related columns | Error / invalid model (both) | — | Same | Yes — TMDL relationships + column `dataType` |
| 23 | **Duplicate values on the one-side** of a relationship | **Queries FAIL** ("Queries fail if duplicate values are detected in a one-side column"); web modeling does **no** validation — latent bomb | — | Same | Data-level; flag every 1-side column as needing a uniqueness check |
| 24 | **Composite model** mixing DL tables with DirectQuery/Dual | Not supported (same model) | — | Supported (Import via web modeling; DirectQuery via XMLA tools) | Yes — table/partition modes in TMDL |
| 25 | **Auto date/time** intelligence in Power BI Desktop | Not supported | — | Supported | Yes — model setting / `LocalDateTable_*` tables |
| 26 | **MDX clients (Excel PivotTables / "Analyze in Excel")** | Docs say MDX clients have "the same limitations as DirectQuery": session-scoped MDX (named sets, calculated members, default members) **not supported**; query-scoped MDX (`WITH`) supported; Direct Lake table **user-defined hierarchies not supported** (Import-table hierarchies are). Docs do **not** say Excel forces fallback — "Excel forces fallback" is UNVERIFIED, do not assert it | — | Same | Yes — `hierarchy` blocks on Direct Lake tables |
| 27 | **Hybrid tables**, **model partitions**, **user-defined aggregations** | Not supported (both flavors) | — | Not supported | Yes |
| 28 | **Semantic model RLS** (DAX RLS) | Supported — does **not** cause fallback. Strongly recommended to pair with a **fixed identity** cloud connection | | | — |
| 29 | Gateway (on-prem or VNet) for refresh | Not supported (both) — cloud connections only | | | Yes |
| 30 | Model + source in **different regions** | Not supported | | | Yes |
| 31 | Multiple model tables from the **same source table** | Only possible via XMLA tools; **Edit tables / refresh error** | | Same | Yes — duplicate `entityName` in partitions |
| 32 | Model created in **My Workspace** | Not supported | | Not supported | Yes |
| 33 | Service principal **profiles** for auth | Not supported (both) | | | — |
| 34 | Bidirectional relationships when the source artifact uses **OneLake security RLS** | n/a | | **Not supported** | Yes — `crossFilteringBehavior: bothDirections` |

## Cost of fallback even when it doesn't fire

Verbatim, query-performance doc: *"fallback relies on hybrid query plans to
support both DirectQuery and VertiScan with some tradeoffs on performance even
when Direct Lake doesn't need to fallback. If possible, disable DirectQuery
fallback to avoid hybrid query plans."*

=> Leaving `Automatic` on costs performance even on a clean model.

## Direct Lake on OneLake vs Direct Lake on SQL

| Aspect | Direct Lake on OneLake | Direct Lake on SQL (analytics endpoint) |
|---|---|---|
| Sources | Tables of **any** Fabric data source backed by Delta tables; **multiple** sources | **Single** Fabric data source; lakehouse or warehouse tables **or views** |
| Connector in M expression | `AzureStorage.DataLake` | `Sql.Database` or `OneLake.SqlAnalytics()` |
| Schema discovery & permission checks | OneLake APIs + OneLake security | SQL analytics endpoint |
| DirectQuery fallback | **Not supported.** Runs exclusively in `DirectLakeOnly`. Recommended for new models | Supported, controlled by `DirectLakeBehavior` |
| Guardrail breach | Refresh **fails**; model unqueryable until Delta tables optimized | Falls back to DQ (if enabled); refresh succeeds **with warning** |
| SQL views | **Not supported** as DL tables. Use a lakehouse **materialized view** (creates Delta tables), or add the view as an Import/DirectQuery table (composite allowed here) | Allowed but **always falls back** |
| Composite models | Yes — DL + Import (web modeling), + DirectQuery/Dual via XMLA tools | No (not in the same model). Workaround: composite model *on top of* the published DL model in Desktop |
| Calculated tables | Yes (preview) — may reference DL tables | No (except calc groups / what-if / field params) |
| Calculated columns | No | No |
| SQL endpoint RLS | Queries **succeed**; SQL RLS is **not applied** (OneLake file access doesn't observe SQL RLS) — flag as a security-design implication | Falls back to DQ (fails if fallback disabled) |
| SQL endpoint OLS/CLS | Not applicable | Yes, but can produce errors |
| OneLake security (table/column/row) | Supported and enforced | n/a |
| Auto date/time | Supported | Not supported |
| Deployment pipeline rules to rebind source | Not directly (use a parameter expression in the connection string) | Supported |
| Query plans | More efficient — no SQL security check needed | Hybrid query plans (fallback-capable) carry overhead |

Creation paths: DL/OneLake can be created from Power BI service, Power BI
Desktop, or the SQL analytics endpoint page. DL/SQL can only be created from the
**SQL analytics endpoint page**. The creation dialog defaults to DL/OneLake if
the endpoint is in **user identity mode**, DL/SQL if in **delegated mode**.

Special trap (verbatim): if a Lakehouse has OneLake security and its SQL
analytics endpoint is **changed to SSO**, OneLake security roles become SQL
granular access rules and *"Direct Lake on SQL falls back to DirectQuery 100% of
the time."*

## TMDL / model-metadata greps

| Check | Grep / inspect | Verdict |
|---|---|---|
| Direct Lake at all? | partition blocks with `mode: directLake`; `compatibilityLevel` >= 1604 | gates the whole skill |
| Which flavor? | shared `expression` — `AzureStorage.DataLake` => OneLake; `Sql.Database` / `OneLake.SqlAnalytics` => SQL | changes every severity below |
| Fallback setting | case-insensitive `directLakeBehavior` on the `model` object. **Absent => `Automatic`** (silent fallback) | recommend `DirectLakeOnly` in dev |
| Calculated columns | column blocks with `type: calculated`, or a `sourceColumn`-less column carrying an `expression =` | unsupported on DL tables |
| Calculated tables | `partition … mode: calculated` / `source =` DAX expression | error on DL/SQL; preview-supported on DL/OneLake. **Exempt** `calculationGroup`, field parameters (`ParameterMetadata` extended property), what-if (`_Values` pattern) |
| Views as sources | partition `entityName` / `schemaName` cross-checked against actual Delta tables (`direct_lake_schema_compare`) | silent fallback (DL/SQL); unsupported (DL/OneLake) |
| Duplicate source tables | two partitions with the same `entityName` | breaks Edit tables / refresh |
| Relationship type mismatch | per `relationship`, compare `dataType` of `fromColumn` vs `toColumn` | error |
| One-side uniqueness | every relationship's to-side column; `toCardinality: one` | queries **fail** on duplicates; web modeling does NOT validate — must probe data |
| Bi-di relationships | `crossFilteringBehavior: bothDirections` | unsupported if the source uses OneLake security RLS |
| Unsupported data types | column `dataType: binary`; GUID/`uniqueidentifier` source types; Delta complex types (struct/array/map) | convert upstream to string |
| User-defined hierarchies on DL tables | `hierarchy` blocks inside DL-mode tables | breaks Excel/MDX clients |
| Auto date/time | `LocalDateTable_*` / `DateTableTemplate_*` tables | unsupported on DL/SQL |
| Composite mixing | any partition `mode` of `import` / `directQuery` / `dual` alongside `directLake` | unsupported on DL/SQL; supported on DL/OneLake |
| Model RLS/OLS | `role` blocks with `tablePermissions` (RLS) or `metadataPermission: none` (OLS) | RLS fine; OLS causes hard errors when touched — fixed identity strongly recommended |
| Hybrid tables / partitions / aggregations | `refreshPolicy`, multiple partitions per DL table, `alternateOf` | unsupported |
| Connection expression uses GUID | SQL endpoint referenced by friendly name instead of GUID | breaks Edit tables / refresh (DL/SQL) |

## Framing, transcoding, residency (why "slow" is often not fallback)

- **Transcoding (column loading):** Direct Lake loads data from OneLake **only
  when a query requests a column for the first time**. On a cold model:
  (a) merge local Parquet dictionaries per column into a global VertiPaq
  dictionary (this merge affects response time); (b) load Parquet column chunks
  into column segments (usually a direct RLE/Bit-Packing remap; if Parquet used
  **plain encoding**, VertiPaq must re-encode => slower); (c) generate **join
  indexes** for relationships used by the query (loads key-column dictionaries
  and the one-side PK segments); (d) apply Delta **deletion vectors** if present.
  Columns then stay **resident**.
- **Framing:** a refresh of a Direct Lake model. Metadata-only, usually
  **seconds**. Analyzes each Delta table's Delta log and re-points the model at
  the latest Parquet files. Sets the **point-in-time baseline** — queries return
  the Delta state as of the most recent successful framing, not necessarily the
  latest. May **evict** resident segments/dictionaries where data changed.
- **Incremental framing:** only column segments belonging to **removed row
  groups** are dropped; dictionaries usually survive and new values are appended.
- **Residency states:** *Cold* (VertiPaq store empty) -> *Semiwarm* (only
  changed/new data must load; also under memory pressure) -> *Warm* (all needed
  columns in memory; performance on par with import) -> *Hot* (warm + VertiScan
  caches populated).

**Column eviction triggers:** framing after a Delta table update; no query used
the column for some time; memory management / capacity memory pressure from
concurrent operations; and *"Due to unforeseen demand for compute and memory
resources, a semantic model might reload onto another Fabric cluster node in cold
state."*

**Reframing triggers:** the model setting **"Keep your Direct Lake data up to
date"** (AutoSync) — **enabled by default**, frames when data modifications are
detected, scoped to changed tables only (Fabric portal -> semantic model settings
-> Refresh); manual refresh; scheduled refresh; Power BI REST API
(enhanced/async refresh); TOM `RequestRefresh` + `SaveChanges`; XMLA `refresh`;
`sempy_labs.directlake.set_autosync()`. Forced cold state for testing: XMLA
`processClear` then `processFull` (`ProcessClear` removes all data and the
Delta-version binding; `ProcessFull` re-frames to the latest commit).

**AutoSync suspension:** Power BI suspends automatic updates after a
non-recoverable refresh error and resumes only after a successful on-demand
refresh. A model that looks "not framed" is often here.

**Cold-cache aggravators (all fixable upstream):** destructive `Overwrite` writes
erase the Delta log => full cold reload; `DELETE`/`UPDATE` rewrite many Parquet
files (a 548K-row rolling-window delete rewrote **all 8** files of a 1B-row
table => 1B-row reload); `OPTIMIZE` replaces files and invalidates segments
(short-term cold penalty, long-term win); many tiny row groups => many tiny
segments and many local dictionaries to merge; **`VACUUM` removing the Delta
version a framed model still references => query errors.**

Also: *"Direct Lake doesn't use delta/Parquet statistics for row group/file
skipping to optimize data loading."*
