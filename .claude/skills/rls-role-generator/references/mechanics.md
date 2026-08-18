# RLS mechanics — combination, propagation, identity, protection scope, performance

## 1. What a role is, and how roles combine

A role = one `modelPermission` (`none | read | readRefresh | refresh | administrator`) plus
zero or more `tablePermission` objects, each a DAX expression evaluated **per row** of that
table, returning TRUE/FALSE. Rows returning TRUE are visible; everything else is completely
removed from the table's point of view. `FALSE()` ⇒ zero rows; `TRUE()` ⇒ all rows.

Two different combinators — do not confuse them:

| Situation | Logic |
|---|---|
| One user assigned to **multiple roles** | **UNION / additive.** MS: "RLS filters become additive… users can see the union of those filters." There is no "once denied, always denied." A `FALSE()` role plus a `TRUE()` role assigned to the same user ⇒ that user sees **everything**. |
| One role with `tablePermission` on **multiple tables** | **AND / intersection.** Users see only rows where **all** of that role's filter expressions return TRUE. |
| Direct Lake on OneLake, OneLake-security roles + model roles | OneLake-security roles are **unioned together first**, then the result is **intersected** with the Direct Lake model's own roles. |

Design consequence (Microsoft guidance): design **one role per audience** that grants
everything that audience needs, rather than composing several roles for one user —
composing roles "can result in unexpected outcomes," precisely because of the additive
rule above.

---

## 2. Propagation through relationships

- Security filters propagate **only over active relationships**. An inactive relationship
  carries nothing; `LOOKUPVALUE` is a value lookup and propagates nothing either — prefer a
  real relationship both for correctness and for cost (§6).
- Default direction is **one-to-many, one → many**, same as ordinary filter propagation,
  and **not** automatically the reverse: the row filter restricts the visible rows of the
  filtered table, and cross-filtering flows in that direction naturally. A restriction
  applied on the "many" side has no single defined parent row to restrict on the "one" side,
  so the engine does not infer a reverse filter.
- MS: *"By default, row-level security filtering uses single-directional filters, whether
  the relationships are set to single direction or bi-directional."* A relationship marked
  bidirectional for ordinary cross-filtering **still does not** carry the security filter
  until **Apply security filter in both directions** is explicitly ticked on that
  relationship.
- **One bidirectional-security relationship per path.** If a table participates in multiple
  bidirectional relationships, only one of them may have the security-bidi option enabled.
- MS caution: enabling it "can negatively impact query performance, especially in models
  with many relationships or large datasets."
- `USERELATIONSHIP()`/`CROSSFILTER()` are **blocked outright** on any relationship that
  carries a security filter — error text: *"The UseRelationship() and CrossFilter()
  functions may not be used when querying '<Table>' because it is constrained by row-level
  security."* Rationale (SQLBI): the engine enforces this with no way to avoid it, because
  overriding the relationship would let a query route around the security filter. The
  sanctioned workaround is `TREATAS` against an inactive relationship's target column — see
  `leak-audit.md` L7 for the caveat that comes with it.
- Many-to-many relationships are "limited" relationships. MS's own partial-RLS sample still
  relies on an M2M `Salesperson ↔ Sales` relationship correctly propagating the
  `Salesperson[EmailAddress]` filter through to `Region`.
- **When the secured attribute sits across a bridge from the fact**, two options: (1) tick
  **Apply security filter in both directions** on the bridge relationship (subject to the
  one-bidi-per-path rule, the perf cost, and Direct Lake/OneLake incompatibility below), or
  (2) — preferred — resolve the bridge inside the filter expression
  (`... IN SELECTCOLUMNS(FILTER(bridge, ...))`) and put the `tablePermission` directly on
  the table the fact relates to. Option 2 needs no bidirectional security at all.

---

## 3. `USERPRINCIPALNAME()` vs `USERNAME()` vs `CUSTOMDATA()`

| | `USERNAME()` | `USERPRINCIPALNAME()` | `CUSTOMDATA()` |
|---|---|---|---|
| Desktop | `DOMAIN\username` | `user@contoso.com` | value set via connection-string `CustomData` or tooling (Tabular Editor 3.25+ supports CustomData testing) |
| Service / Report Server | the user's UPN | the user's UPN | value passed by the calling app |
| Embedded, app-owns-data | `EffectiveIdentity.Username` value passed by the app | same | `EffectiveIdentity.CustomData` |
| Service principal as effective identity | app ID or empty string | app ID or empty string | the only workable identity channel |
| B2B guest | often UPN-like, similar to `USERPRINCIPALNAME()` | either `user@partner.com` **or** `user_partner.com#EXT#@yourtenant.onmicrosoft.com` — format **not guaranteed** | n/a |

**Always use `USERPRINCIPALNAME()`, never `USERNAME()`, for dynamic RLS.** Because Desktop
and the Service disagree on what `USERNAME()` returns, an expression built on it behaves
differently depending on where it runs. MS: "Because `USERNAME()` and
`USERPRINCIPALNAME()` often return the same value for B2B guests, most implementations use
`USERPRINCIPALNAME()` for consistency."

- **UPN is not the same as email.** MS: build the mapping table against the value
  `USERPRINCIPALNAME()` actually returns, not the Entra `mail` attribute — alias mailboxes
  are the classic break.
- **Case sensitivity:** DAX string comparison is case-insensitive by default, so
  `Jane.Doe@co.com = jane.doe@co.com` is TRUE in DAX. ⚠️ UNVERIFIED: under **DirectQuery**
  the comparison is pushed to the source, so the source's own collation decides — a
  case-sensitive source collation could break the match. This is an inference from
  DirectQuery pushdown behavior, not a stated fact in the sources reviewed; verify against
  the actual source collation before assuming case-insensitivity in DQ.
- A UPN can change (name change, marriage) — a documented cause of a user suddenly losing
  all access; the mapping table needs an update path, not just an initial load.
- **When `CUSTOMDATA()` is the right tool:** app-owns-data / service-principal embedding
  where the end user has no Entra identity in your tenant, or the filter key isn't an
  identity at all (tenant ID, customer ID, job role). Because the calling app can pass
  literally anything, the fail-closed rules (§ below, and `leak-audit.md` L10) are
  mandatory here, not optional hardening.
- **Guest-in-group caveat:** Entra security groups containing B2B guests may not resolve
  correctly for RLS role membership. Workaround: add external users to the role directly by
  email address, or drop group-based membership and use dynamic RLS keyed on
  `USERPRINCIPALNAME()` instead.

---

## 4. Bidirectional security filtering — recap

Bidirectional cross-filtering on a relationship does **not** automatically carry the
security filter (§2). It must be explicitly enabled per relationship via
**Apply security filter in both directions**, at most one such relationship per filter
path, and it carries a real performance cost that scales with model size and relationship
count. It is also **not supported** on a Direct Lake model when the source artifact relies
on OneLake-security RLS (§7).

---

## 5. What RLS does **not** protect

- **Objects.** RLS filters table *rows*. It cannot restrict access to tables, columns, or
  measures — that is **OLS** (`columnPermission ... = none`), a different mechanism
  entirely, configured the same way in TMDL/XMLA.
- **Detail vs. summary.** RLS cannot hide detail rows while exposing a summary of them —
  users always see either the details or the summarized data for whatever rows the filter
  admits. Faking this split deliberately is exactly the intentional-partial-RLS pattern
  covered in `leak-audit.md`.
- **Users with Write permission.** RLS is enforced only for **Viewer**. Workspace Admin,
  Member, or Contributor — and anyone with item-level Write — are exempt from RLS entirely,
  regardless of client used. "Anyone with edit permissions can see all data from a semantic
  model, irrespective of whether you set up RLS."
- **Analyze in Excel / XMLA is *not* a bypass for Viewers** — RLS is enforced for Viewers
  even when they have Build permission and use Analyze in Excel. The actual bypass is the
  permission level (Write), not the client protocol.
- **Metadata enumeration.** Users with Build+ can enumerate tables/columns/relationships via
  XMLA/REST even when they cannot read the underlying data — secured object *names* remain
  discoverable.
- **Service principals** cannot be added as RLS role members; RLS is not applied when a
  service principal is the final effective identity. Use embed tokens with
  `EffectiveIdentity` instead.
- **Sibling access paths.** Model RLS scope is that model only. On Direct Lake, *"queries
  sent to the SQL analytics endpoint will bypass data access permissions enforced by the
  semantic model."* If a user can reach the lakehouse/warehouse/SQL endpoint directly,
  model RLS is irrelevant there — push the rule down to **OneLake security**, or use a
  **fixed-identity** cloud connection to prevent that direct reach in the first place.
- **Publish to web** does not work with RLS at all.
- **Microsoft 365 Groups** cannot be RLS role members.
- A user denied everything by their filter, or hitting an inaccessible field, sees the same
  message as a deleted field — "to these users, it looks like the report is broken." This is
  a UX fact worth pairing with the "no access" diagnostic message (see `patterns.md` §3.2),
  not a protection gap.

---

## 6. Performance

- The filter expression is evaluated **per query**, not cached per user — an expensive
  expression is paid on every query, every time.
- Filter on **dimensions**, never facts: a rule on a 100-row dimension is cheap; the same
  shape of rule on a billion-row fact is a full scan per query.
- **Avoid `LOOKUPVALUE` in a filter expression** where a relationship could do the same job
  — MS explicitly warns against it, and `LOOKUPVALUE` evaluated row-by-row inside a filter
  multiplies out. The hierarchy-plus-multiple-positions pattern
  (`patterns.md` §4.4) that combines `CROSSJOIN` with `LOOKUPVALUE` is the single most
  expensive pattern in this skill — call out its cost explicitly whenever it's used, and
  prefer the single-hierarchy or flattened-hierarchy alternatives when the extra positions
  can instead be modeled as extra `UserAccess` rows.
- Bidirectional security carries the same "can negatively impact query performance,
  especially in models with many relationships or large datasets" caution as ordinary
  bidirectional cross-filtering, compounded by being evaluated per query.
- Measure the actual cost with Performance Analyzer: run once with no role applied, once
  under **View As**, and compare visual query durations — do not estimate cost by
  inspection alone.
- ⚠️ UNVERIFIED (community-sourced, no first-party statement found): Power BI is widely
  reported to maintain **separate query caches per unique combination of security roles**,
  so a model with many distinct roles fragments the cache and lowers the hit rate. This is
  consistent with, and reinforces, the first-party "one role per audience, minimal role
  count" guidance in §1, but treat the specific caching mechanics as unconfirmed.
- Premium **query caching** covers only the initial report-page load and is scoped
  per-identity/role; it does not help with intra-session interaction.

---

## 7. Direct Lake interactions

**Whether RLS forces a fallback to DirectQuery depends entirely on where the RLS lives.**
Query-evaluation order on Direct Lake on SQL endpoints:

1. Semantic-model **OLS** hit ⇒ **error** (visuals fail outright).
2. SQL-endpoint **CLS**/denied table hit ⇒ **error**.
3. SQL-endpoint **RLS**, or a **view**, is touched ⇒ **falls back to DirectQuery** (if DQ
   fallback is disabled, the query fails instead).
4. Capacity guardrails exceeded ⇒ falls back to DirectQuery.
5. Otherwise ⇒ served in-memory (Direct Lake's fast path).

Key facts to warn the user with:

- **Semantic-model RLS does not force a fallback** — dynamic RLS defined in the model runs
  entirely in VertiPaq, same as Import mode.
- **SQL-analytics-endpoint RLS does force a fallback** on Direct Lake on SQL.
- **Direct Lake on OneLake has no DirectQuery fallback at all** — a SQL-endpoint RLS hit or
  a guardrail breach there produces an **error**, not a slowdown.
- If a Lakehouse has OneLake security *and* its SQL endpoint is switched from fixed-identity
  to SSO, "Direct Lake on SQL falls back to DirectQuery 100% of the time."
- **Bidirectional relationships are not supported** in a Direct Lake model when the source
  artifact relies on OneLake-security RLS.
- OneLake security "doesn't support dynamic definitions or complex role configurations, such
  as combining multiple OLS and RLS roles across related tables" — consolidate to one role
  per user there.
- Guidance on where to put the rule: enforce in **OneLake security** for cross-engine
  consistency when users might reach the source directly; use **semantic-model RLS** when
  consumers are denied lakehouse/warehouse access **and** the cloud connection uses a
  **fixed identity** (SSO implies the user could reach the source directly and bypass model
  rules — see `leak-audit.md` L11).
- The Direct Lake **owner** must retain read access to the source tables, or framing fails
  at refresh.

---

## 8. Aggregation interactions

- To work correctly with RLS, filter expressions must filter **both** the aggregation table
  and the detail table — the correct shape is a rule on a **shared dimension** that is on
  the filtering side of relationships to both.
- A rule that filters **only the detail** table is allowed, but the aggregation is then
  silently never used to answer that role's queries — "it would be insecure to answer
  queries from the aggregation table if the RLS filter can't be applied." Correctness is
  preserved; performance is not.
- A rule that filters **only the aggregation** table and not the detail is **disallowed** —
  the engine errors rather than risk returning insecure aggregated data. This is the one
  leak class (`leak-audit.md` L6) the engine actively blocks for you.
- Aggregation tables are hidden and read-only, which is itself a mitigation: "read-only
  access avoids security concerns when used with RLS."
- **Automatic aggregations must not be enabled** over a DirectQuery source using SSO with
  source-side dynamic views/security — automatic aggregations "aren't aware of these data
  source-level controls," so correctness cannot be ensured per user. Since August 2022,
  Power BI also **ignores import-mode aggregation tables over SSO-enabled sources** for the
  same reason.

---

## 9. Composite models

⚠️ UNVERIFIED — no first-party page specific to RLS-in-composite-models beyond the general
regular-vs-limited relationship distinction (only Import↔Import is a "regular" cross-source
relationship; any M2M relationship is always "limited"). Because RLS propagates strictly
over active relationships, expect security propagation across a **limited** relationship to
behave differently from a **regular** one — **verify this empirically against the specific
model** rather than assuming standard one-to-many propagation holds. Also relevant: RLS
defined on a **remote** model in a DirectQuery-over-Analysis-Services composite chain is
enforced by that remote model itself, and is not visible to, or editable by, the local
model's author.
