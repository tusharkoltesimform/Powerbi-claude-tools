---
name: rls-role-generator
description: >-
  Translate plain-English data access rules into working Power BI row-level
  security: role definitions, DAX filter expressions, a security bridge table
  design, TMDL role files, a test-user matrix, and a data-leak audit of the
  model. Use when the user wants to set up, review, fix, or test RLS. Triggers:
  "set up row level security", "RLS", "row-level security", "users should only
  see their own data", "restrict data by region", "restrict by branch/store/
  department", "dynamic RLS", "static RLS", "security role", "user mapping
  table", "manager should see their team", "region plus child branches",
  "test my RLS", "does my RLS leak", "RLS not filtering", "USERPRINCIPALNAME",
  "CUSTOMDATA", "multi-tenant embedded security", "audit my security roles".
metadata:
  version: 0.1.0
---

# RLS Role Generator

Turn a sentence like *"branch managers see only their branch; regional managers see
their region plus all child branches; auditors see everything read-only"* into
shippable Power BI RLS: roles, DAX filter expressions, the security table design,
TMDL files, a test-user matrix, and a leak audit.

Read `powerbi-modeling/references/RLS.md` for the foundations (static vs dynamic,
filter-the-dimension, basic `USERPRINCIPALNAME` mapping, bidirectional caution).
This skill assumes those and goes further: natural-language→DAX translation, the
leak catalogue, hierarchical access, TMDL role authoring, and testing.

## Scope

**In scope:** role design, DAX filter expressions, security/bridge table schema,
TMDL/TMSL role files, test-user matrices, leak audits of an existing model, and
the mechanics that make RLS behave the way it does.

**Out of scope — redirect, do not improvise:**
- Hiding columns, measures, or whole tables → that is **OLS**, not RLS. RLS filters
  *rows only*. See `references/tmdl-roles.md` for `columnPermission`.
- Hiding detail rows while exposing summaries → RLS cannot do this. Users see either
  the details or the summary. Use partial RLS (`references/leak-audit.md`) as a
  deliberate, documented disclosure, or split the model.
- Workspace/app permissions, sharing, Fabric item permissions.
- OneLake security rule authoring (mentioned only where it interacts with model RLS).

## Non-negotiable generation rules

Apply these to every role you write. If a rule conflicts with a user request,
**warn and stop — do not guess.**

1. Put the `tablePermission` on the **dimension**, never the fact, and let it propagate.
2. Use `USERPRINCIPALNAME()`, never `USERNAME()`. `USERNAME()` returns `DOMAIN\user`
   in Desktop but a UPN in the Service — the same expression behaves differently in
   the two places.
3. **Fail closed.** Every filter expression must either be membership-based
   (`... IN <table>`, inherently closed) or terminate in an explicit `FALSE()`.
   Never leave an `IF`/`SWITCH` whose else-branch is `TRUE()` or omitted.
4. **One role per audience.** Roles are additive (UNION) — a single `TRUE()` role
   assigned alongside a restrictive one grants everything.
5. Auditor / "sees all" role = `modelPermission: read` with **no** `tablePermission`.
   Do not write `TRUE()` in a table permission; an empty role is equivalent, clearer,
   and not mistakable for a bug.
6. Every calculated table, island table, and imported rollup either gets the same
   filter rule in **every** role, or is documented in writing as intentional partial
   RLS with its disclosure risk stated.
7. Ship the diagnostic measure `Who Am I = USERPRINCIPALNAME()` (hidden diagnostics
   page) and a "you have no access, contact X" empty-state message driven by
   `COUNTROWS(<security rows for me>) = 0`.
8. When an access rule is ambiguous (who counts as "their team"? does a regional
   manager see the region row itself or only its branches? what happens to an
   unmapped user?) — **ask, don't assume.** A wrong guess here ships a data leak.

## Workflow

1. **Elicit the rules in plain English.** For each audience capture: who they are
   (group or individual), what entity scopes them (region/branch/customer/employee),
   whether scope is one value or many, whether it rolls up a hierarchy, whether
   there is a superuser, and what an unmapped user must see (default: nothing).
2. **Inspect the model** before writing anything: tables, active relationships,
   calculated tables/columns, tables with zero relationships, existing roles,
   storage mode (Import / DirectQuery / Direct Lake / composite). This inventory is
   the input to both role design and the leak audit.
3. **Pick the pattern** (below). Prefer the simplest that satisfies the rules.
4. **Design the security table** if the pattern is bridge- or hierarchy-based.
   Schema in `references/patterns.md`; hide it and expose no measures over it.
5. **Generate DAX filter expressions** from the translation table.
6. **Write TMDL roles** to `definition/roles/<Role Name>.tmdl` —
   `references/tmdl-roles.md`. Round-trip through Tabular Editor or Desktop's TMDL
   view before shipping.
7. **Generate the test-user matrix** including the mandatory edge cases —
   `references/testing.md`.
8. **Run the leak audit** against the model — `references/leak-audit.md`. Report
   every unsecured copy of secured data and its disposition.
9. **Report** with: roles created, security-table spec, test matrix, leak-audit
   findings, and an explicit list of warnings (bidirectional security required,
   few-member dimension, Contributor+ users exempt from RLS, etc.).

### Pattern selection

| Signals in the rules | Pattern | Where the depth is |
|---|---|---|
| Fixed, small, stable set of scopes; no user list | **Static** — one role per scope, literal predicate | `references/patterns.md` |
| The scoping value already lives on a dimension row next to the user's identity | **Direct mapping** — `Dim[Email] = USERPRINCIPALNAME()` | `references/patterns.md` |
| Users have 0..n scopes; scopes change without a model edit; superusers exist | **Bridge table** — hidden `UserAccess` mapping table | `references/patterns.md` |
| "…plus everything under them", ragged or unknown depth, org chart | **Parent-child hierarchy** — `PATH` + `PATHCONTAINS` | `references/patterns.md` |
| Fixed depth (Region→Branch) and both levels are grantable | **Flattened hierarchy** — OR over level keys (cheaper; prefer this) | `references/patterns.md` |
| No Entra identity for the consumer (app-owns-data embedding, multi-tenant) | **`CUSTOMDATA()`** — mandatory fail-closed validation | `references/mechanics.md` |
| Audiences never need a consolidated view and perf matters most | **No RLS** — one model per audience via query parameters | `references/patterns.md` |

## Plain-English → DAX (condensed)

Model assumed: `DimRegion`, `DimBranch`, `OrgUnit`, `FactSales`, and a hidden
`UserAccess(UserPrincipalName, RegionKey, BranchKey, AccessAll, ValidFrom, ValidTo)`.
Full expressions, variants, and fail-closed wrappers: `references/patterns.md`.

| Plain-English rule | Filter on | DAX (abbreviated) |
|---|---|---|
| "Users see only their own records" | `DimCustomer` | `DimCustomer[Email] = USERPRINCIPALNAME()` |
| "This role is the West region" (static) | `DimRegion` | `DimRegion[Region] = "West"` |
| "Each user sees the region(s) assigned to them" | `DimRegion` | `DimRegion[RegionKey] IN SELECTCOLUMNS(FILTER(UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME()), "K", UserAccess[RegionKey])` |
| "Multiple regions per user" | `DimRegion` | *Same expression* — extra mapping rows do it. No DAX change; prove it with test T5. |
| "Branch managers see only their branch" | `DimBranch` | same shape on `UserAccess[BranchKey]` |
| "Regional managers see their region **plus all child branches**" | `DimBranch` | `DimBranch[BranchKey] IN MyBranches \|\| DimBranch[RegionKey] IN MyRegions` — grant a branch row or a region row; the OR gives the rollup free |
| "…same, but ragged/unknown depth" | `OrgUnit` | `PATHCONTAINS(OrgUnit[Path], MAXX(FILTER(OrgUnit, OrgUnit[Email] = USERPRINCIPALNAME()), OrgUnit[ID]))` with `Path = PATH(OrgUnit[ID], OrgUnit[ParentID])` |
| "Managers see themselves and their whole downline" | `DimEmployee` | same `PATHCONTAINS` — a node's own ID is in its own path, so self is included |
| "Manager sees direct reports only" | `DimEmployee` | `DimEmployee[ID] = Me \|\| DimEmployee[ManagerID] = Me` |
| "Everyone sees global/shared rows plus their own" | `DimCustomer` | `DimCustomer[OwnerEmail] = USERPRINCIPALNAME() \|\| DimCustomer[IsShared] = TRUE()` |
| "Sees nothing until explicitly granted" | `DimRegion` | `IF(COUNTROWS(MyRows) = 0, FALSE(), DimRegion[RegionKey] IN SELECTCOLUMNS(MyRows, "K", UserAccess[RegionKey]))` |
| "Superuser / CEO sees everything" | `DimRegion` | `AccessAll` flag OR'd with the membership test — prefer a boolean column over an `"ALL"` sentinel string |
| "Read-only auditor sees all" | — | Separate role, `modelPermission: read`, **no** `tablePermission`. Never `TRUE()`. |
| "Exclude a sensitive segment from everyone except X" | `DimProduct` | `DimProduct[Segment] <> "Restricted" \|\| USERPRINCIPALNAME() IN SELECTCOLUMNS(FILTER(UserAccess, UserAccess[AccessRestrictedSegment] = TRUE()), "U", UserAccess[UserPrincipalName])` |
| "Entitlement starts/ends on a date" | `DimRegion` | add `ValidFrom`/`ValidTo` to the `FILTER` predicate |
| "Multi-tenant embedded: each tenant sees its own data" | `DimTenant` | `DimTenant[TenantCode] = CUSTOMDATA()` **plus** a non-blank + known-value check |
| "Hide the salary column from most users" | — | **Not RLS.** `columnPermission <col> = none` (OLS). |

## The central trap — get the mechanism right

Do **not** repeat the common myth that `ALL` / `REMOVEFILTERS` / `ALLSELECTED`
"bypasses RLS". They cannot. Microsoft Learn is explicit: a DAX expression can't
override RLS — *"it can't even determine that RLS is enforced."*

The row filter restricts the set of rows the table *has*, from the query's point of
view. It is not an entry in the filter context, so functions that clear filter
context cannot touch it.

- `CALCULATE(SUM(Sales[Amount]), ALL(Sales))` for a West-only user returns the
  **West** total, not the company total.
- `ALL(Customer)` returns all *RLS-visible* customers.
- So percent-of-total measures do not **leak** — they **misbehave** (always 100% at
  the user's grand total). That is a correctness/UX bug. Name it as such, and warn
  that the usual "fix" people reach for is one of the real leaks below.

**Real leaks come from reading data through a path the row filter never reached:**
calculated tables and columns (evaluated at refresh with no user identity, so
unsecured values get baked in), disconnected island tables, imported rollup tables,
and `TREATAS`/`LOOKUPVALUE` sidesteps.

Microsoft documents this exact mechanism as a *feature* — "Design partial RLS" —
with its own small-cell warning: with only two regions, a user can derive the other
region's revenue from the unsecured total. Use that as the teaching device: partial
RLS is legitimate **only** when it is deliberate, auditable, and written down.

## Leak audit — checklist summary

Run every line against the model. Full "why it leaks → fixed DAX" for L1–L11:
`references/leak-audit.md`.

| ID | Check |
|---|---|
| L1 | Every **calculated table** over a secured fact — covered by a `tablePermission` in *every* role? |
| L2 | Every **calculated column** baking an aggregate/rank/share over a secured fact → convert to a measure |
| L3 | `USERPRINCIPALNAME`/`USERNAME`/`CUSTOMDATA` used in a calculated column or table → no user identity at refresh; move to the role filter |
| L4 | Every table with **zero active relationships** — does any column derive from secured rows? |
| L5 | Every **imported pre-aggregated / rollup** table — same rule, keyed on the same dimension |
| L6 | **Aggregation** tables — the rule must filter a dimension on the filtering side of *both* agg and detail |
| L7 | `TREATAS` / `LOOKUPVALUE` / `CONTAINSROW` / `INTERSECT` in measures crossing a boundary the security filter never crossed |
| L8 | Measures reading the **security/user table** itself — hide it, expose no columns, consider OLS |
| L9 | Any role with `TRUE()`, no `tablePermission` where one is expected, or `modelPermission` above `read` |
| L10 | Any filter expression whose else-branch is `TRUE()` or absent (**fail-open**) |
| L11 | Access paths outside the model: SQL analytics endpoint, paginated reports, drillthrough to an unsecured table, Q&A/Copilot |
| L12 | **Small-cell risk**: secured dimension has ≤ ~3 members *and* a partial-RLS total exists ⇒ other members are derivable |

## Always warn the user when

- Bidirectional security filtering is required (perf cost; one bidi per path; **not
  supported** in Direct Lake when the source relies on OneLake-security RLS).
- `LOOKUPVALUE` or `CROSSJOIN` appears in a filter expression (evaluated per query).
- The secured dimension has very few members (residual disclosure).
- The model is Direct Lake and source-side RLS exists (fallback on Direct Lake on
  SQL; hard **error** on Direct Lake on OneLake).
- The source is DirectQuery + SSO (`Test as role` / `View as role` unavailable).
- Users hold workspace Admin/Member/Contributor or item Write — **RLS is not
  enforced for them**, whatever roles exist.
- Service principals are the effective identity — they cannot be RLS members.
- Microsoft 365 Groups are proposed as role members — unsupported; use security,
  distribution, or mail-enabled groups, or individual users.
- B2B guests are in scope — UPN format is not guaranteed; guests inside Entra
  security groups may not resolve for role membership.
- `Publish to web` is wanted — it does not work with RLS at all.

## References

| File | Read when |
|---|---|
| [`patterns.md`](references/patterns.md) | Writing filter expressions — full plain-English→DAX catalogue, security-table schema, hierarchical RLS in depth, fail-closed wrappers, the no-RLS alternative |
| [`leak-audit.md`](references/leak-audit.md) | Auditing an existing model, or deciding whether a leak is intentional partial RLS — L1–L11 with fixes, static-analysis rules |
| [`tmdl-roles.md`](references/tmdl-roles.md) | Writing role files — TMDL syntax, member forms, OLS `columnPermission`, TMSL JSON and its omitted-property-deletes trap |
| [`testing.md`](references/testing.md) | Building or running the test plan — matrix template, mandatory edge cases, Desktop vs Service vs programmatic testing, `evaluate_dax_impersonation` |
| [`mechanics.md`](references/mechanics.md) | Explaining behaviour or debugging — role combination logic, propagation, bidirectional security, UPN/USERNAME/CUSTOMDATA, what RLS does not protect, performance, Direct Lake, aggregations, composite models |

---

## The `planning/` folder

**The design goes to `planning/`; the TMDL role files still go to the model.** The document holds the plain-English rules, the DAX filter reasoning, the test-user matrix, and the leak-audit findings — the parts a reviewer and an auditor need, and which are not recoverable from the role files alone.

### Read it before you start

`planning/` is the project's shared memory. Other skills write what they
learned there, and this skill is expected to pick it up rather than re-derive
it or contradict it.

Before doing anything else:

1. **List `planning/`.** If it doesn't exist, there's no prior context — carry on.
2. **Read `planning/INDEX.md`** if present. It's a one-line-per-document table,
   the cheapest way to see what already exists.
3. **Read the documents relevant to this task** — see the table below.
4. **Say what you found and used**, in one line. If a document exists and you
   deliberately ignored it, say why. Silently ignoring prior work is how two
   skills end up building contradictory things.

Respect provenance labels in what you read. Documents mark findings *verified*
vs. *inferred*, and record sample sizes and open questions. Never promote an
inference to a fact just because it appears in a file — and never treat a
document's open questions as answered.

Documents can be stale. If one describes a model, database, or report that no
longer matches what you can observe, **what you can observe wins** — and the
discrepancy is worth reporting, since it means either the document is out of
date or something changed unexpectedly.

**Documents worth reading for this skill:**

| Document | Why it matters here |
|---|---|
| `requirements-*.md` | **phase 7** holds the access rules and licensing context this skill implements |
| `data-discovery-*.md` | shows whether the user/region mapping tables the design needs actually exist |
| `model-review-*.md` | relationship directions and calculated tables determine whether RLS can leak |

### Write your output here

```
planning/rls-design-<model>.md
```

Create `planning/` in the project root if it doesn't exist. Slugify the name
part (lowercase, hyphens).

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous
version was preserved. These documents are a record of what was known when;
overwriting destroys that.

### Every document starts with this header

```markdown
> **Written by:** `rls-role-generator` · **Date:** <YYYY-MM-DD>
> **Based on:** <the evidence used — live model, database via MCP, planning/x.md, client brief>
> **Status:** <draft / reviewed with user / superseded by planning/y.md>
> **Related:** <sibling planning/ documents>
```

Without that header a reader can't tell how much to trust the contents or
whether something newer has replaced it.

### Update the index

Append one line to `planning/INDEX.md` (create it with this header if absent):

```markdown
# Planning Index

| Date | Document | Written by | Status | Summary |
|------|----------|------------|--------|---------|
```

One line, one document, newest last. This is what the next skill — and the
person running it — reads first.

### Tell the user — before and after

**Never write silently.** A file the user doesn't know exists is worse than no
file: they will re-ask for the work, and a later skill will find a document
nobody has reviewed and treat it as agreed.

**Before writing**, say so in one line, naming the path:

> *"Writing this up to `planning/<the-file>.md`."*

If this skill only writes conditionally, this is also the moment to say *why*
it warrants a document rather than an inline answer.

**After writing**, confirm with:

- the **path**, so they can open it
- a **3–5 line summary** — the headline finding and the biggest open item
- **what else changed** — the index line added, or a prior version preserved
- the **suggested next step**, naming the skill and the scope

Never paste the whole document back into chat. Writing it to disk was the
point; repeating it burns the context the file exists to save.
