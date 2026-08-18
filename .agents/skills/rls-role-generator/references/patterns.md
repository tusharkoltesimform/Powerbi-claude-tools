# RLS Patterns — plain-English rules to complete DAX

Assumed model throughout:

```
DimRegion   (RegionKey, Region)
DimBranch   (BranchKey, Branch, RegionKey)          -- flattened hierarchy
OrgUnit     (ID, ParentID, Level, Email, Path)      -- parent-child hierarchy
DimCustomer (CustomerKey, Email, OwnerEmail, IsShared)
DimEmployee (ID, ManagerID, Email, Path)
FactSales   (BranchKey, CustomerKey, OrderDate, Revenue)
UserAccess  (hidden security bridge — schema below)
```

**Always place the `tablePermission` on the dimension** and let it propagate to the
fact over active relationships. A rule on a 100-row `DimRegion` is cheap; the same
rule on a billion-row fact is a scan per query.

---

## 1. The security bridge table

```
UserAccess                        -- HIDDEN; no measures over it; consider OLS
  UserPrincipalName   text        -- must match USERPRINCIPALNAME() exactly, not the Entra `mail` attribute
  RegionKey           key         -- nullable; grant at region level
  BranchKey           key         -- nullable; grant at branch level
  AccessAll           boolean     -- optional superuser flag
  ValidFrom           date        -- optional; enables time-bounded entitlement + "deactivated user" tests
  ValidTo             date        -- optional; blank = open-ended
```

One row **per user per entitlement**. Multi-entitlement needs no schema change —
just more rows. Do **not** create a physical relationship from `UserAccess` to the
dimension unless something else needs it; the `IN SELECTCOLUMNS(FILTER(...))` pattern
reads it as a table and avoids having to enable bidirectional security.

Generalise `RegionKey`/`BranchKey` to a single `EntityKey` column only when there is
exactly one grant level; separate columns are what makes the region-plus-branches OR
work (§4.2).

---

## 2. Static and direct-mapping patterns

### 2.1 Static — one role per fixed scope

```dax
DimRegion[Region] = "West"
```

```dax
'Store'[Store Code] IN { "1", "2", "4" }
```

Use only when the set of scopes is small and stable and you accept a role per scope.
Role names cannot contain a comma (`London,ParisRole` is rejected). In the DAX role
editor, **always use commas** as argument separators, even in semicolon locales.

### 2.2 Direct mapping — identity is already on the dimension

```dax
DimCustomer[Email] = USERPRINCIPALNAME()
```

Inherently fail-closed: an unknown UPN matches nothing. Verify the column holds the
*UPN*, not an alias mailbox address.

### 2.3 Global rows plus own rows

```dax
DimCustomer[OwnerEmail] = USERPRINCIPALNAME() || DimCustomer[IsShared] = TRUE()
```

`IsShared` must be a real boolean with no blanks — a blank evaluates false, which is
the safe direction, but blanks in `OwnerEmail` combined with a blank `USERPRINCIPALNAME()`
(service principal) would match. Add the fail-closed guard from §5 if service
principals can reach the model.

---

## 3. Bridge-table (dynamic) patterns

### 3.1 Canonical multi-entitlement filter

On `DimRegion`:

```dax
DimRegion[RegionKey] IN
    SELECTCOLUMNS (
        FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ),
        "RegionKey", UserAccess[RegionKey]
    )
```

Equivalent form, also common in the field:

```dax
VAR Regions =
    CALCULATETABLE (
        VALUES ( UserAccess[RegionKey] ),
        UserAccess[UserPrincipalName] = USERPRINCIPALNAME ()
    )
RETURN
    DimRegion[RegionKey] IN Regions
```

> Which of the two is faster on current engines is **not established** — both are in
> wide use. Measure with Performance Analyzer under *View As* rather than assuming.

> `VAR` inside a role `filterExpression` is widely used and accepted by the DAX role
> editor, but I have no explicit Microsoft statement permitting it. If you need to be
> conservative (older tooling, XMLA-scripted deployment), inline the expressions and
> verify by round-tripping through Tabular Editor.

### 3.2 Deny-by-default (explicit fail-closed)

`IN` is already fail-closed, but make it loud when the requirement is
"sees nothing until granted", and so the intent survives later edits:

```dax
VAR MyRows =
    FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () )
RETURN
    IF (
        COUNTROWS ( MyRows ) = 0,
        FALSE (),
        DimRegion[RegionKey] IN SELECTCOLUMNS ( MyRows, "K", UserAccess[RegionKey] )
    )
```

Ship the companion empty-state so this does not become a support ticket — an unmapped
user sees an empty report and cannot tell it from a broken one:

```dax
Access Notice =
IF (
    COUNTROWS ( FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ) ) = 0,
    "You have no data access. Contact the BI team to request access.",
    BLANK ()
)
```

### 3.3 Superuser — boolean flag (preferred)

```dax
VAR Upn     = USERPRINCIPALNAME ()
VAR MyRows  = FILTER ( UserAccess, UserAccess[UserPrincipalName] = Upn )
VAR SeesAll = CALCULATE ( MAX ( UserAccess[AccessAll] ), MyRows ) = TRUE ()
VAR MyKeys  = SELECTCOLUMNS ( MyRows, "K", UserAccess[RegionKey] )
RETURN
    IF (
        COUNTROWS ( MyRows ) = 0,
        FALSE (),
        SeesAll || DimRegion[RegionKey] IN MyKeys
    )
```

### 3.4 Superuser — `"ALL"` sentinel (works, but avoid in generated code)

```dax
VAR Rgn =
    CALCULATETABLE (
        VALUES ( UserAccess[Region] ),
        UserAccess[UserPrincipalName] = USERPRINCIPALNAME ()
    )
RETURN
    OR ( "ALL" IN Rgn, DimRegion[Region] IN Rgn )
```

One role, no extra column — but `"ALL"` is a magic string that must never collide
with a real region name, and a single data-entry typo grants global access. Prefer
§3.3. If the user insists, warn about the collision and typo risk explicitly.

### 3.5 Time-bounded entitlement

```dax
VAR MyRows =
    FILTER (
        UserAccess,
        UserAccess[UserPrincipalName] = USERPRINCIPALNAME ()
            && UserAccess[ValidFrom] <= TODAY ()
            && ( ISBLANK ( UserAccess[ValidTo] ) || UserAccess[ValidTo] >= TODAY () )
    )
RETURN
    IF (
        COUNTROWS ( MyRows ) = 0,
        FALSE (),
        DimRegion[RegionKey] IN SELECTCOLUMNS ( MyRows, "K", UserAccess[RegionKey] )
    )
```

`TODAY()` in a *filter expression* is evaluated per query — correct. The same logic in
a **calculated column** freezes at refresh time — wrong. Same trap applies to
`DimDate[FiscalYear] = YEAR(TODAY())`.

### 3.6 Exclude a sensitive segment from everyone except X

```dax
DimProduct[Segment] <> "Restricted"
    || USERPRINCIPALNAME () IN
        SELECTCOLUMNS (
            FILTER ( UserAccess, UserAccess[AccessRestrictedSegment] = TRUE () ),
            "U", UserAccess[UserPrincipalName]
        )
```

Note `<>` against a blank `Segment`: blank `<> "Restricted"` is TRUE, so unclassified
products stay visible. If unclassified must be hidden, write
`NOT ISBLANK(DimProduct[Segment]) && DimProduct[Segment] <> "Restricted" || ...` and
confirm the intent with the user first.

---

## 4. Hierarchical RLS — "region plus all child branches"

Two designs solve the headline case. Choose deliberately.

| | (a) Parent-child `PATH` | (b) Flattened hierarchy |
|---|---|---|
| Depth | Ragged / unknown / changes | Fixed and known (Region → Branch) |
| Cost | `PATHCONTAINS` per row of the hierarchy table | Two `IN` membership tests — cheapest |
| Grant granularity | Any node | Only the modelled levels |
| Maintenance | `Path` calculated column must refresh | Level keys already on the dimension |
| **Choose when** | Org chart, employee downlines, arbitrary depth | Region/branch, country/state/store — **prefer this** |

### 4.1 (a) Parent-child hierarchy

Model region and branch as nodes of **one** self-referencing table and relate facts
to the **Branch** node:

```
OrgUnit ( ID, ParentID, Level ∈ {Company, Region, Branch}, Email )
FactSales.BranchKey → OrgUnit.ID   (active, one-to-many)
```

Step 1 — calculated column on the hierarchy table:

```dax
Path = PATH ( OrgUnit[ID], OrgUnit[ParentID] )
```

Step 2 — role filter expression on the **same** table:

```dax
PATHCONTAINS (
    OrgUnit[Path],
    MAXX ( FILTER ( OrgUnit, OrgUnit[Email] = USERPRINCIPALNAME () ), OrgUnit[ID] )
)
```

`MAXX(FILTER(...))` is deliberate: it yields a scalar even when the identity matches
zero or several rows. Zero rows → BLANK → `PATHCONTAINS` false → **fail-closed**,
which is what you want.

This one expression solves both audiences at once. A branch manager's node is a leaf,
so `PATHCONTAINS` matches only that branch. A regional manager's node is the region,
so every branch whose `Path` contains the region ID matches — "region plus all child
branches" with no per-level special-casing and no second role. A node's own ID is in
its own path, so self is always included.

Optional flattening for display only (not for security):

```dax
ManagerLevel2 = LOOKUPVALUE ( OrgUnit[Name], OrgUnit[ID], PATHITEM ( OrgUnit[Path], 2, 1 ) )
```

`PATHITEM(<path>, <position>, 1)` — the third argument returns an integer; use `0`
(or omit) for text. `PATHLENGTH` gives the depth if you need a level column.

### 4.2 (b) Flattened hierarchy — recommended for fixed depth

Grant a branch manager a `BranchKey` row; grant a regional manager a `RegionKey` row.
The OR gives "region plus all child branches" free, because every child branch row
already carries its region key.

```dax
VAR Upn = USERPRINCIPALNAME ()
VAR MyRows      = FILTER ( UserAccess, UserAccess[UserPrincipalName] = Upn )
VAR MyBranches  = SELECTCOLUMNS ( MyRows, "K", UserAccess[BranchKey] )
VAR MyRegions   = SELECTCOLUMNS ( MyRows, "K", UserAccess[RegionKey] )
RETURN
    IF (
        COUNTROWS ( MyRows ) = 0,
        FALSE (),
        DimBranch[BranchKey] IN MyBranches
            || DimBranch[RegionKey] IN MyRegions
    )
```

**Blank-key trap.** A branch-manager row has `RegionKey` blank and a region-manager
row has `BranchKey` blank, so `MyBranches`/`MyRegions` contain blanks. If any
`DimBranch` row has a blank key, it will match. Either enforce non-blank keys in the
dimension, or filter the blanks out:

```dax
VAR MyBranches = SELECTCOLUMNS ( FILTER ( MyRows, NOT ISBLANK ( UserAccess[BranchKey] ) ), "K", UserAccess[BranchKey] )
VAR MyRegions  = SELECTCOLUMNS ( FILTER ( MyRows, NOT ISBLANK ( UserAccess[RegionKey] ) ), "K", UserAccess[RegionKey] )
```

Test T8 in `testing.md` exists to catch exactly this.

### 4.3 Manager sees direct reports only (no downline)

```dax
VAR Me = MAXX ( FILTER ( DimEmployee, DimEmployee[Email] = USERPRINCIPALNAME () ), DimEmployee[ID] )
RETURN
    DimEmployee[ID] = Me || DimEmployee[ManagerID] = Me
```

Fail-closed: unmapped identity → `Me` is BLANK → matches only rows with blank `ID`
(none, if `ID` is a key).

### 4.4 (c) Hierarchy plus many-to-many — user holds several positions

Each position sees its own subtree. Applied to the `Organization` table:

```dax
[ID] IN
DISTINCT (
    SELECTCOLUMNS (
        FILTER (
            ADDCOLUMNS (
                CROSSJOIN (
                    FILTER (
                        'Users Organizations',
                        'Users Organizations'[User ID] =
                            LOOKUPVALUE ( Users[ID], Users[Email], USERPRINCIPALNAME () )
                    ),
                    Organization
                ),
                "Path Contains This Organization",
                    PATHCONTAINS ( Organization[Path], [Organization ID] )
            ),
            [Path Contains This Organization]
        ),
        "Organization ID", Organization[ID]
    )
)
```

Why DAX-only rather than relationships: single-direction relationships will not
propagate through the M2M bridge to the hierarchy, and making them bidirectional
*blocks* visibility of subordinate positions.

**Cost warning — state this to the user.** The `CROSSJOIN` is O(positions × org rows)
**per query**, and there is a `LOOKUPVALUE` inside it. This is the most expensive
pattern in this skill. Prefer §4.1 or §4.2 and model the extra positions as extra
`UserAccess` rows if at all possible.

### 4.5 When the secured attribute is across a bridge from the fact

Two options:

1. Tick **Apply security filter in both directions** on the bridge relationship —
   subject to one-bidi-per-path, the perf caution, and the Direct Lake/OneLake-security
   incompatibility. See `mechanics.md`.
2. **Preferred:** resolve the bridge inside the filter expression
   (`... IN SELECTCOLUMNS(FILTER(bridge, ...))`) and put the `tablePermission`
   directly on the table the fact is related to. No bidirectional security needed.

---

## 5. Fail-closed vs fail-open

Bad — every unexpected identity gets everything:

```dax
IF ( USERNAME () = "Worker", [Type] = "Internal", TRUE () )
```

Good — enumerate every expected value, terminate with `FALSE()`:

```dax
IF (
    USERNAME () = "Worker",
    [Type] = "Internal",
    IF ( USERNAME () = "Manager", TRUE (), FALSE () )
)
```

The rationale is sharpest in embedded ("embed for your customers") scenarios: app
logic can pass **any** value as the effective identity, so `Wrker` must not mean
"everything". Generalise it as a hard rule: every generated filter expression is
membership-based, or it terminates in an explicit `FALSE()`.

---

## 6. Embedded / multi-tenant with `CUSTOMDATA()`

```dax
VAR Tenant = CUSTOMDATA ()
RETURN
    IF (
        ISBLANK ( Tenant ) || NOT ( Tenant IN VALUES ( DimTenant[TenantCode] ) ),
        FALSE (),
        DimTenant[TenantCode] = Tenant
    )
```

The non-blank *and* known-value checks are mandatory, not defensive polish: the
calling app can pass anything, including an empty string. Test both the happy path
and a garbage value (`testing.md` T12/T13).

---

## 7. The no-RLS alternative — offer it when it fits

One model per audience, filtered at load time by **query parameters**, one
workspace/app per audience. Microsoft sanctions this.

- **Gains:** better query performance, smaller models, simpler security surface,
  and `Publish to web` becomes usable (it does not work with RLS at all).
- **Costs:** content duplication, N refreshes, and no consolidated view for a user
  who legitimately spans audiences.

Recommend it when audiences never overlap, the audience count is small and static,
and RLS perf or complexity is the pain point.
