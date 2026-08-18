# TMDL role syntax, OLS, and TMSL

Write roles to `definition/roles/<Role Name>.tmdl` — one role object per file, tab-indented,
multi-line DAX indented under the assignment. **Always round-trip generated TMDL through
Tabular Editor or Desktop's TMDL view before shipping** — several details below are
confirmed only for the common case, and a round-trip catches malformed syntax immediately.

TMDL "optimizes role members representation for the most common scenario: Microsoft Entra
ID and Windows Identity."

---

## 1. Building blocks

- `role '<Role Name>'` — top-level object.
- `modelPermission: none | read | readRefresh | refresh | administrator`
- `description: <text>` — optional, put the plain-English rule here so the role is
  self-documenting.
- `tablePermission <Table> = <DAX filter expression>` — the row filter for that table.
  Multi-line DAX is written indented under the `=`.
- `columnPermission <Column> = none` — OLS: hides that column from members of this role.
  This is **not** RLS; it restricts an object, not rows.
- `member '<name>'` — role membership. Forms:
  - `member 'user@company.com'` — default type, a user.
  - `member 'group@domain.com' = group` — a security/distribution/mail-enabled group.
    **Microsoft 365 Groups cannot be role members** — use a security, distribution, or
    mail-enabled group, or add individual users.
  - `member <identifier> = activeDirectory` — Windows identity.
  - `identityProvider = <customProviderName>` — non-Entra identity provider.
  - Member **ID is not serialized** — it assumes the same value as the member name.

Role names cannot contain a comma. In the DAX role editor itself, always use **commas** as
argument separators, even in semicolon-locale installs.

---

## 2. Complete working examples

### 2.1 Dynamic role — bridge-table mapping

```tmdl
role 'Region Dynamic'
	modelPermission: read
	description: Users see only the regions granted to them in UserAccess; AccessAll grants all.

	tablePermission DimRegion =
			DimRegion[RegionKey] IN
				SELECTCOLUMNS (
					FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ),
					"RegionKey", UserAccess[RegionKey]
				)

	member 'sg-powerbi-regional-managers@contoso.com' = group
	member 'branch.mgr.b101@contoso.com'
```

### 2.2 Dynamic role — parent-child hierarchy

```tmdl
role 'Org Hierarchy'
	modelPermission: read
	description: PATHCONTAINS grants a node plus every descendant; a leaf grants only itself.

	tablePermission OrgUnit =
			PATHCONTAINS (
				OrgUnit[Path],
				MAXX ( FILTER ( OrgUnit, OrgUnit[Email] = USERPRINCIPALNAME () ), OrgUnit[ID] )
			)
```

### 2.3 Read-only "sees all" role — never `TRUE()`

```tmdl
role 'Auditor'
	modelPermission: read
	description: Read-only, sees all rows. No tablePermission => no row filter, by design.

	member 'sg-powerbi-auditors@contoso.com' = group
```

Do not write `TRUE()` in a `tablePermission` to mean "sees everything" — an empty role with
no `tablePermission` at all is equivalent, clearer to a reviewer, and cannot be mistaken for
a forgotten filter (see `leak-audit.md` L9).

### 2.4 Static role, plus OLS in the same role

```tmdl
role 'StoreRole'
	modelPermission: read

	tablePermission Store = 'Store'[Store Code] IN {"1","2","4"}

	tablePermission Employee =
			columnPermission employeeId = none      // OLS: hide the column from this role
```

⚠️ UNVERIFIED formatting detail: the exact indentation/nesting of `columnPermission`
underneath `tablePermission` is asserted by community sources and listed as a
`tablePermission` child in the TMDL reference, but a full first-party verbatim example was
not found. Round-trip this specific shape through Tabular Editor or Desktop's TMDL view
before relying on it — if the round-trip changes the shape, trust the round-tripped
version.

### 2.5 Time-bounded, superuser-flag role

```tmdl
role 'Region Dynamic With Superuser'
	modelPermission: read

	tablePermission DimRegion =
			VAR Upn     = USERPRINCIPALNAME ()
			VAR MyRows  =
					FILTER (
						UserAccess,
						UserAccess[UserPrincipalName] = Upn
							&& UserAccess[ValidFrom] <= TODAY ()
							&& ( ISBLANK ( UserAccess[ValidTo] ) || UserAccess[ValidTo] >= TODAY () )
					)
			VAR SeesAll = CALCULATE ( MAX ( UserAccess[AccessAll] ), MyRows ) = TRUE ()
			VAR MyKeys  = SELECTCOLUMNS ( MyRows, "K", UserAccess[RegionKey] )
			RETURN
				IF (
					COUNTROWS ( MyRows ) = 0,
					FALSE (),
					SeesAll || DimRegion[RegionKey] IN MyKeys
				)
```

⚠️ `VAR` inside a `filterExpression` is widely used in practice and accepted by the DAX
role editor, but no explicit Microsoft statement permitting it was found in research. If
you need to be conservative (older tooling, strict XMLA-scripted deployment), inline the
expression instead and verify by round-tripping.

### 2.6 DAX UDF inside a role filter — optional, advanced

Seen in the wild as a DRY mechanism for repeated filter logic:

```tmdl
role 'Account Managers'
	modelPermission: read

	tablePermission Customers = RLS.ApplySimpleRLS ( 'Customers'[Account Manager] )
```

⚠️ UNVERIFIED whether DAX user-defined functions are supported inside `filterExpression`
across all current Fabric/Power BI versions. Treat as advanced/optional; verify support in
the target environment before generating this shape.

---

## 3. TMSL JSON equivalent

`modelPermission` enum: `none | read | readRefresh | refresh | administrator`.

`tablePermissions[]` items: `{ name, filterExpression, annotations }` — **`name` is the
table name being filtered**, not the role. `filterExpression` may be a plain string or an
**array of strings** (one element per line, for multi-line DAX).

`members[]` items are one of:
- `WindowsModelRoleMember`: `{ memberName, memberId }`
- `ExternalModelRoleMember`: `{ memberName, memberId, identityProvider, memberType: "auto" | "user" | "group" }`

```json
{
  "roles": [
    {
      "name": "Region Dynamic",
      "description": "Dynamic RLS by UserAccess mapping table",
      "modelPermission": "read",
      "members": [
        {
          "memberName": "sg-powerbi-regional-managers@contoso.com",
          "memberType": "group",
          "identityProvider": "AzureAD"
        }
      ],
      "tablePermissions": [
        {
          "name": "DimRegion",
          "filterExpression": [
            "DimRegion[RegionKey] IN",
            "    SELECTCOLUMNS (",
            "        FILTER ( UserAccess, UserAccess[UserPrincipalName] = USERPRINCIPALNAME () ),",
            "        \"RegionKey\", UserAccess[RegionKey]",
            "    )"
          ]
        }
      ]
    }
  ]
}
```

Use with a `createOrReplace` or `alter` command.

### The omitted-property-deletes trap

**Critical rule, verified against the TMSL roles reference:** "When creating, replacing, or
altering a role object, specify **all** read-write properties of the object. Omission of a
read-write property is considered a deletion of that property."

Concretely: if you send a `createOrReplace` for a role and omit its `members` array (because
you were only touching `tablePermissions`), the omitted `members` are **deleted**, not left
alone. The same applies to `tablePermissions` if you were only touching membership.

**Consequence for generation: always emit the complete role object** — every existing
member and every existing table permission, not just the ones being changed — on every
`createOrReplace`/`alter` call. Never do a partial-property TMSL update against a role that
already exists in the deployed model without first reading back its current full
definition.
