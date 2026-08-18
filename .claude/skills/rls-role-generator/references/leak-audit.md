# RLS Leak Audit — L1–L12

The row filter restricts the rows a table *has*, from the query's point of view. It is
not an entry in the filter context, so `ALL`/`REMOVEFILTERS`/`ALLSELECTED` cannot touch
it — MS Learn is explicit that a DAX expression "can't even determine that RLS is
enforced." `CALCULATE(SUM(Sales[Amount]), ALL(Sales))` for a West-only user returns the
**West** total, not the company total. Percent-of-total measures do not leak from this —
they *misbehave* (always ~100% at the user's own grand total), which is a correctness/UX
bug, not a security bug. Do not let a fix for that bug become one of the leaks below.

**Every real leak here is data read through a path the row filter never reached.**
Microsoft documents the mechanism itself as a *feature* — "Design partial RLS" — using a
calculated table that stores an unsecured company-wide total next to a secured fact, with
its own warning attached: *"if there are only two regions… it would be possible for a
report user to calculate revenue for the other region."* Use that framing on every item
below: an unsecured second copy of secured data is only acceptable when it is deliberate,
auditable, and written down as intentional partial RLS. Anything else is a bug.

Run every ID below against the model and report a disposition for each hit: **fixed**,
**intentional partial RLS (documented)**, or **flagged, needs owner decision**.

---

## L1 — Calculated table over a secured fact

**Why it leaks.** Calculated tables (`SUMMARIZECOLUMNS`, `SUMMARIZE`, `ADDCOLUMNS`,
`GROUPBY`, `DISTINCT` of secured columns) materialize at **refresh time**, with no user
identity in scope. Nothing filters them again at query time unless a role explicitly adds
a `tablePermission` on that table.

**Example.**

```dax
-- Calculated table: computed once at refresh, for every region at once
SalesRevenueSummary =
SUMMARIZECOLUMNS (
    Sales[OrderDate],
    "RevenueAllRegion", SUM ( Sales[Revenue] )
)

-- Any user in any role can read the unsecured company-wide number
Revenue % All Region =
DIVIDE ( SUM ( Sales[Revenue] ), SUM ( SalesRevenueSummary[RevenueAllRegion] ) )
```

A West-only user's `SUM(Sales[Revenue])` is correctly restricted; the denominator is not —
this is the intentional-partial-RLS pattern MS documents, and it is a leak the moment
nobody decided to accept the disclosure risk.

**Static-analysis check.** List every calculated table. For each, check whether it (or the
dimension it should key off) is on the filtering side of an active relationship reached by
a `tablePermission` in **every** role. Grep TMDL/model for `= SUMMARIZECOLUMNS(`, `=
SUMMARIZE(`, `= ADDCOLUMNS(`, `= GROUPBY(`, `= DISTINCT(` at the table-definition level.

**Fix.** Add the same filter rule to the calculated table in every role (see the TMDL
pattern below), or delete it and compute the ratio in DAX over the secured fact directly,
or keep it and write down the disclosure as accepted partial RLS.

```tmdl
role 'Region Dynamic'
	modelPermission: read

	tablePermission DimRegion =
			DimRegion[RegionKey] IN
				SELECTCOLUMNS (
					FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ),
					"RegionKey", UserAccess[RegionKey]
				)

	// L1 mitigation: the summary table gets the SAME rule
	tablePermission SalesRevenueSummary =
			SalesRevenueSummary[RegionKey] IN
				SELECTCOLUMNS (
					FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ),
					"RegionKey", UserAccess[RegionKey]
				)
```

---

## L2 — Calculated column baking an aggregate over a secured fact

**Why it leaks.** Same refresh-time evaluation as L1, but the value is stored per row on
the fact itself, so it looks secured (it's "in" the fact table) while actually holding an
unsecured, whole-table aggregate baked in at load.

**Example.**

```dax
-- Calculated column: computed once at refresh, over ALL rows regardless of who will query it
Sales[PctOfCompany] = DIVIDE ( Sales[Revenue], SUMX ( ALL ( Sales ), Sales[Revenue] ) )
```

Every row's `PctOfCompany` reflects the true company-wide share — a West-only user can sum
`Sales[Revenue] / Sales[PctOfCompany]` for any visible row and recover the company total.

**Static-analysis check.** Grep calculated columns for `CALCULATE`, `ALL(`, `SUM(`,
`AVERAGE(`, `RANKX(` where the source is a secured fact table.

**Fix.** Convert to a measure — measures evaluate per query, inside the caller's filter
context, so they inherit RLS correctly:

```dax
Pct Of Company = DIVIDE ( SUM ( Sales[Revenue] ), CALCULATE ( SUM ( Sales[Revenue] ), REMOVEFILTERS () ) )
```

(This measure is safe *and* correctly returns the user's own 100%-at-top behavior — see
the framing note above; it is not a leak, just possibly not what the author wanted.)

---

## L3 — Identity functions used outside a role filter expression

**Why it leaks.** `USERPRINCIPALNAME()`/`USERNAME()`/`CUSTOMDATA()` return **no** value —
or an undefined one — when evaluated at refresh time, because refresh has no signed-in
user. A calculated column or calculated table that references one of these functions does
not do what its author thinks; it either freezes on the refresh identity (a service
account) or errors.

**Example.**

```dax
-- WRONG: calculated column, evaluated once at refresh under the refresh identity
Sales[OwnerCheck] = IF ( Sales[OwnerEmail] = USERPRINCIPALNAME (), "Mine", "Other" )
```

**Static-analysis check.** Grep every calculated column and calculated table definition for
`USERPRINCIPALNAME`, `USERNAME`, `CUSTOMDATA`.

**Fix.** Move the identity check into the role's `filterExpression` (or into a measure),
which is evaluated per query under the querying user's identity.

---

## L4 — Disconnected / island table holding secured values

**Why it leaks.** A table with zero active relationships cannot receive a propagated
filter and, unless it carries its own `tablePermission`, no role filter reaches it at all —
budgets, targets, benchmarks, or an "all company" snapshot table sit fully exposed.

**Static-analysis check.** Enumerate every table with zero active relationships. For each,
ask: does any column here derive from, or duplicate, secured rows?

**Fix.** Give the island table its own `tablePermission` in every role (same shape as
L1's fix), or relate it to the secured dimension so propagation reaches it, or document it
as intentional partial RLS if genuinely audience-agnostic (e.g. a public exchange-rate
table).

---

## L5 — Imported pre-aggregated / rollup table from the source

**Why it leaks.** Functionally identical to L1, but the rollup was built upstream in ETL
rather than in a DAX calculated table — it is easy to miss in a DAX-focused review because
it's "just a table," not an obviously derived one.

**Static-analysis check.** Data-lineage review of every fact-shaped table: does its source
query aggregate rows that are secured downstream?

**Fix.** `tablePermission` on it, keyed on the same dimension the primary fact is secured
through.

---

## L6 — Aggregation table not covered by the same RLS filter as its detail table

**Why it leaks.** An aggregation is another representation of the same detail data at a
coarser grain. If the securing dimension filters the detail fact but not the aggregation
table (or vice versa), the two disagree on what a given user should see.

The engine partially protects you here: a rule that filters **only** the agg table and not
the detail is **disallowed outright** — the engine errors, because it would be insecure to
answer from the agg table without the same filter reaching the detail. A rule that filters
**only** the detail table is *allowed*, but the agg is then silently never used for that
role's queries — a correctness/perf bug, not a leak, but worth flagging.

**Fix.** Put the `tablePermission` on the **shared dimension** that is on the filtering
side of relationships to both the aggregation table and the detail table, so both are
covered by construction.

---

## L7 — `TREATAS`/`LOOKUPVALUE`/`CONTAINSROW`/`INTERSECT` crossing a boundary the filter never reached

**Why it leaks.** Security filters propagate only over **active relationships**.
`LOOKUPVALUE` performs a value lookup, not a relationship traversal, so it carries no
filter propagation at all. `TREATAS` synthesizes a filter on a column directly, which is
sometimes the *sanctioned* workaround for a `USERELATIONSHIP`/`CROSSFILTER` restriction
under RLS (the engine blocks those two functions outright when the relationship carries a
security filter) — but `TREATAS` used carelessly can route around the path RLS was meant
to travel.

**Example — the sanctioned workaround, still a review item:**

```dax
Delivered Amount 2 =
CALCULATE (
    [Sales Amount],
    ALL ( 'Date' ),
    TREATAS ( VALUES ( 'Date'[Date] ), Sales[Delivery Date] )
)
```

SQLBI's own caveat: this "preserves security semantics only if the underlying data model
correctly implements security logic." Treat every `TREATAS` touching a secured table as a
required review item, not a safe substitute for a relationship.

**Static-analysis check.** Grep measures for `TREATAS`, `LOOKUPVALUE`, `CONTAINSROW`,
`INTERSECT` where the source table is a secured dimension or fact.

**Fix.** Prefer an active relationship and rely on propagation. Where `TREATAS` is the only
option (inactive-relationship workaround), verify the target table is itself
RLS-constrained through some other active relationship, and document why the workaround is
necessary.

---

## L8 — Measures reading the security/user table itself

**Why it leaks.** The `UserAccess`/security table is usually left unsecured on purpose —
the role filter needs to read it to find *the current user's* rows. But if any
report-facing measure or visual is allowed to read arbitrary rows of that table, it exposes
every other user's entitlements (who has access to what).

**Static-analysis check.** Check whether any user-facing measure or visual references
columns of the security/mapping table directly (not just inside a role filter
expression).

**Fix.** Hide the security table. Expose no columns from it to report authors. Consider
OLS (`columnPermission ... = none`) on it as belt-and-suspenders if any role must have
`modelPermission` above `read` on it for another reason.

---

## L9 — A role that grants everything, additively

**Why it leaks.** Roles are **additive**: a user assigned to multiple roles sees the
**union** of every role's visible rows, not the intersection, and there is no
"once denied, always denied" principle. A `TRUE()` table permission — or a missing
`tablePermission` where one is expected, or `modelPermission` above `read` — assigned
alongside a restrictive role grants that user everything, silently.

**Example.** `Workers` role with a restrictive filter + `Managers` role with `TRUE()` on
the same table, assigned to the same user ⇒ that user sees **everything**, because the
union wins.

**Static-analysis check.** Enumerate every role's filter expressions. Flag: any literal
`TRUE()` in a `tablePermission`; any table you'd expect a `tablePermission` on that has
none; any `modelPermission` other than `read` (an auditor must be `read`, never
`readRefresh`/`refresh`/`administrator`).

**Fix.** One role per audience; design a single role that grants a user everything they
need rather than composing multiple roles (MS's own recommendation — composing roles
"can result in unexpected outcomes"). A read-only "sees all" role should be
`modelPermission: read` with **no** `tablePermission** at all, never `TRUE()`.

---

## L10 — Fail-open dynamic filter

**Why it leaks.** Any identity the author did not anticipate falls into whatever branch is
left over. If that branch is `TRUE()` or the `IF`/`SWITCH` has no final branch at all, the
unanticipated identity sees everything. This matters most in embedded/app-owns-data
scenarios, where the calling application can pass **any** string as the effective identity
— MS's own words: *"app logic can pass any value as an effective identity user name."*

**Example — bad:**

```dax
IF ( USERNAME () = "Worker", [Type] = "Internal", TRUE () )
```

**Fixed:**

```dax
IF (
    USERNAME () = "Worker",
    [Type] = "Internal",
    IF ( USERNAME () = "Manager", TRUE (), FALSE () )
)
```

**Static-analysis check.** Look for `IF`/`SWITCH` in any `filterExpression` whose
final/else branch is `TRUE()` or omitted.

**Fix.** Enumerate every expected value explicitly; terminate with `FALSE()`. Or prefer a
membership form (`... IN <table>`), which is inherently fail-closed because an unmatched
value simply matches no rows.

---

## L11 — Access paths outside the model's own roles

**Why it leaks.** Model-level RLS scope is that model only. If a user can reach the same
data through a different path, that path's own access control (or lack of it) is what
governs — model RLS is irrelevant there. Documented sibling paths:

- **SQL analytics endpoint** (Direct Lake / lakehouse): *"queries sent to the SQL analytics
  endpoint will bypass data access permissions enforced by the semantic model."* Push rules
  down to **OneLake security** when users have source access, or use a **fixed-identity**
  cloud connection when they must not have direct source access.
- **Paginated reports** over the same source, not going through the semantic model's roles.
- **Drillthrough** to an unsecured table not covered by the same role.
- **Q&A / Copilot** and other natural-language surfaces — not validated by `Test as role`
  in the Service (see `testing.md`).
- **XMLA/Analyze in Excel** is *not* a bypass for Viewers (RLS is enforced there too) — the
  real bypass is workspace **Write** permission (Admin/Member/Contributor), which exempts a
  user from RLS entirely regardless of client. Anyone with Build+ can also enumerate
  secured table/column *names* via XMLA/REST even without reading the data.

**Static-analysis check.** Inventory every access surface reaching the same underlying
data: SQL endpoint exposure, paginated reports, drillthrough targets, Copilot/Q&A
enablement, and the workspace role/item-permission list.

**Fix.** Ensure the underlying access path itself enforces an equivalent control (OneLake
security, fixed-identity connections, endpoint-level permissions) — model RLS cannot reach
these paths by definition.

---

## L12 — Small-cell disclosure risk

**Why it leaks.** This is not a bypass of RLS — RLS is working exactly as designed — but a
statistical-disclosure risk that intentional partial RLS (L1/L4/L5) makes concrete.
Microsoft's own partial-RLS documentation flags it directly: *"Take care to avoid
disclosing sensitive facts. If there are only two regions in this example, then it would
be possible for a report user to calculate revenue for the other region."* The fewer
members a secured dimension has, the more precisely a user can back out everyone else's
values from an unsecured total or average.

**Example.** With `DimRegion` holding only `West` and `East`, a West-only user who can read
an unsecured company-wide `SalesRevenueSummary[RevenueAllRegion]` can compute
`East = Total - West` exactly — full disclosure of a value they were never granted.

**Static-analysis check.** For every table flagged under L1/L4/L5 as *intentional* partial
RLS, count the distinct members of the securing dimension. Flag any case with roughly
three or fewer members (the smaller the count, the sharper the derivation) as a residual
disclosure risk requiring explicit sign-off, not just a "documented" note.

**Fix.** There is no DAX fix — the total genuinely must not be more precise than the
consumer is allowed to know. Aggregate the disclosed total to a coarser grain (e.g. a
world region rather than a two-member region split), suppress the partial-RLS total
entirely, or accept and document the residual-disclosure risk as a deliberate business
decision with a named owner.
