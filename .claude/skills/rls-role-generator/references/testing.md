# Testing RLS — matrix, edge cases, Desktop/Service/programmatic

## 1. Test-user matrix template

One row per (test identity × role assignment); assert every column, not just visible row
count — a leak often shows up only in a measure or a "leak probe" column.

| # | Test identity | Roles assigned | Scenario | Expected visible dim rows | Expected fact rows | Expected measure value(s) | Pass/Fail |
|---|---|---|---|---|---|---|---|
| T1 | `branch.mgr.b101@co.com` | Dynamic Access | leaf: one branch | Branch 101 only | 1,204 | `Total Revenue` = 84,500 | |
| T2 | `region.mgr.west@co.com` | Dynamic Access | region + all child branches (B101…B117) | 17 branches | 21,880 | `Total Revenue` = 1,455,300 | |
| T3 | `ceo@co.com` | Dynamic Access | superuser flag `AccessAll = TRUE` | all branches | all | grand total | |
| T4 | `auditor@co.com` | Auditor (`modelPermission: read`, no `tablePermission`) | sees all | all | all | grand total | |
| T5 | `multi.region@co.com` | Dynamic Access | two mapping rows (West + North) — **union**, not the last row only | union of both regions' rows | union | sum of both | |
| T6 | `both.roles@co.com` | Dynamic Access **+** Auditor | multi-role **UNION, not intersection** — restrictive + unrestricted role together sees everything | all | all | grand total | |
| T7 | `nobody@co.com` | Dynamic Access | **unmapped user** — fail-closed | 0 | 0 | BLANK | |
| T8 | `blankkey@co.com` | Dynamic Access | mapping row with a NULL/blank `EntityKey`/`RegionKey` — must **not** match dimension rows that happen to have a blank key | 0 | 0 | BLANK | |
| T9 | `deactivated@co.com` | Dynamic Access | row past `ValidTo`, or row removed entirely — deactivated user | 0 | 0 | BLANK | |
| T10 | `guest_partner.com#EXT#@tenant.onmicrosoft.com` | Dynamic Access | B2B guest, `#EXT#` UPN form | per mapping row — **inspect actual `USERPRINCIPALNAME()` value first**, format is not guaranteed | | | |
| T11 | `JANE.DOE@CO.COM` | Dynamic Access | UPN casing differs from the mapping table | same result as `jane.doe@co.com` | | | |
| T12 | *(embedded)* `CustomData = "Tenant42"` | Embedded | `CUSTOMDATA()` happy path | Tenant42 rows only | | | |
| T13 | *(embedded)* `CustomData = "Tnant42"` (typo/garbage) | Embedded | fail-closed check — garbage/unknown value | 0 | 0 | BLANK | |
| T14 | `contributor@co.com` | *(none needed)* | workspace **Contributor** — confirm RLS is **not enforced**, and that this is the intended exemption | all | all | grand total | |
| T15 | any mapped user | Dynamic Access | **leak probe**: does every calculated table / island table / rollup respect RLS? | any unsecured-copy measure (e.g. `SalesRevenueSummary`-based) must equal the user's own total, unless partial RLS is explicitly intended and documented | | | |
| T16 | a hierarchy **root** node's owner | Dynamic Access (parent-child) | top-of-hierarchy grant — must see the whole tree below it | all descendants | all | grand total for that subtree | |
| T17 | a hierarchy **leaf** node's owner | Dynamic Access (parent-child) | leaf grant — must see only itself | 1 node | leaf-only | leaf-only total | |

Mandatory edge cases, condensed: **unmapped user** • multiple mapping rows for one user
(union within a role) • **multi-role union, not intersection** • blank/NULL in the
security column • hierarchy **root** • hierarchy **leaf** (and ideally a mid-level node) •
**deactivated/removed user** • guest UPN **casing** and `#EXT#` form • superuser flag •
embedded `CUSTOMDATA` happy path **and** garbage value • a user with workspace Write
(RLS off — confirm intended) • every partial-RLS/unsecured-table leak probe.

---

## 2. Testing in Power BI Desktop

**Modeling ▸ View As** — pick one or more roles, or supply an "Other user" string to
substitute for `USERNAME()`/`USERPRINCIPALNAME()`.

**Real gap to flag:** with `USERNAME()`, Desktop returns `DOMAIN\user`, but the Service
returns the UPN — the same expression behaves differently in the two places, which is
exactly why this skill mandates `USERPRINCIPALNAME()` and never `USERNAME()`. A clean
Desktop **View As** pass does not prove a clean Service pass by itself; treat it as the
first pass, not the only one.

Not supported: **View As does not work for DirectQuery models with SSO** — you must sign
in as a real Viewer to validate those.

Use **Performance Analyzer** while **View As** is active to compare query durations against
no role applied — this is the standard way to measure the cost of a filter expression
(bidirectional security, `LOOKUPVALUE`, hierarchy `PATHCONTAINS`/`CROSSJOIN` patterns).

---

## 3. Testing in the Power BI Service

Semantic model ▸ **… ▸ Security** ▸ pick a role ▸ **… ▸ Test as role**. Use
**"Now viewing as"** to test a role combination or a specific person; use **"Viewing"** to
switch to another report in the same workspace while testing.

Documented limits — all treat as hard constraints, not suggestions:
- Dashboards, paginated reports, Q&A visuals, Quick Insights, and Copilot are **not**
  validated by Test as role.
- Only reports in the **same workspace** as the semantic model can be tested this way.
- **Not supported for DirectQuery + SSO** models — sign in as a real Viewer instead.

**Critical, real testing gap — flag this explicitly whenever dynamic RLS is in play:**
*"Test as role uses your own identity when evaluating dynamic RLS expressions."*
`USERPRINCIPALNAME()` under Test as role returns **your own UPN**, not the simulated
user's. Test as role simulates **role membership**, not **authentication context**. This
means it **cannot validate**:
- B2B guests (their actual UPN format, `#EXT#` resolution, etc.)
- service principals as the effective identity
- embedded / app-owns-data flows using `CUSTOMDATA()` or `EffectiveIdentity`

For all three, the only valid test is **signing in as the real identity** (or, for
embedded, driving the embed token's `EffectiveIdentity` programmatically — see §4).

---

## 4. Programmatic testing

**Confirmed function** (semantic-link-labs):

```python
sempy_labs.evaluate_dax_impersonation(dataset, dax_query, user_name=None, workspace=None)
```

Runs a DAX query against a semantic model via the REST API, impersonating the given
`user_name`, and returns a pandas DataFrame. Documented caveat: "The REST API has
significant limitations compared to the XMLA endpoint." ⚠️ UNVERIFIED: whether it accepts
an explicit *roles* list in addition to `user_name`, and the exact permission required to
impersonate — verify against the installed semantic-link-labs version before relying on
either.

Harness shape — build the test-user matrix above into assertions, and always include a
**leak probe** row per calculated/island/rollup table found in the leak audit:

```python
import pandas as pd

tests = pd.DataFrame([
    {"user": "branch.mgr.b101@co.com", "dax": 'EVALUATE ROW("V", [Total Revenue])',      "expected": 84500},
    {"user": "nobody@co.com",          "dax": 'EVALUATE ROW("V", [Total Revenue])',      "expected": None},
    {"user": "region.mgr.west@co.com", "dax": 'EVALUATE ROW("V", COUNTROWS(DimBranch))', "expected": 17},
    # leak probe: an unsecured-copy table must return the USER's number, not the global one
    {"user": "branch.mgr.b101@co.com",
     "dax": 'EVALUATE ROW("V", SUM(SalesRevenueSummary[RevenueAllRegion]))', "expected": 84500},
])

for t in tests.itertuples():
    got = sempy_labs.evaluate_dax_impersonation(dataset=MODEL, dax_query=t.dax, user_name=t.user)
    assert_close(got.iloc[0, 0], t.expected)
```

The leak-probe row is the important part: if `SalesRevenueSummary` is truly unsecured, this
assertion fails loudly (it will return the company-wide number instead of 84,500) — this
single assertion shape catches leak-audit items L1/L4/L5.

**Alternative, first-party route:** the XMLA endpoint with `EffectiveUserName`/`Roles` set
in the connection string (SSMS, Tabular Editor, DAX Studio). ⚠️ UNVERIFIED: the exact
Power BI Premium/Fabric connection-string property names for this were not confirmed in
research beyond Tabular Editor's blog noting an impersonation preview, and CustomData
testing support from Tabular Editor v3.25 onward. Verify against current tooling docs
before scripting against it.
