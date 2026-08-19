# The `planning/` folder — conventions

Read this **before your first write to `planning/` in a session**. It holds the
rules that apply to every document any skill writes there. The `SKILL.md` stub
covers what to read and where to write; this covers how.

`planning/` is the project's shared memory. Skills write what they learned; other
skills — and the person running them — read it instead of re-deriving it.

---

## Reading

1. List `planning/`. Missing folder means no prior context — carry on.
2. Read `INDEX.md` if present: one line per document, the cheapest way to see
   what exists.
3. Read the documents your `SKILL.md` read-table names as relevant.
4. Say in one line what you found and used. If a document exists and you
   deliberately ignored it, say why — silently ignoring prior work is how two
   skills end up building contradictory things.

### Respect what documents say about themselves

Documents label findings **verified** vs. **inferred**, record **sample sizes**,
and list **open questions**. Never promote an inference to a fact because it
appears in a file, and never treat an open question as answered.

### Observation beats documentation

If a document describes a model, database, or report that no longer matches what
you can observe, **what you observe wins** — and the discrepancy is worth
reporting, because either the document is stale or something changed
unexpectedly.

---

## Writing

### Never overwrite

If the target filename exists, write `-2`, `-3` etc. and say the previous version
was preserved. These documents record what was known when; overwriting destroys
that.

### Provenance header — every document starts with this

```markdown
> **Written by:** `direct-lake-fallback-checker` · **Date:** <YYYY-MM-DD>
> **Based on:** <evidence used — live model, database via MCP, planning/x.md, client brief>
> **Status:** <draft / reviewed with user / superseded by planning/y.md>
> **Related:** <sibling planning/ documents>
```

Without it a reader can't tell how much to trust the contents, or whether
something newer has replaced it.

### Update the index

Append one line to `planning/INDEX.md`, creating it with this header if absent:

```markdown
# Planning Index

| Date | Document | Written by | Status | Summary |
|------|----------|------------|--------|---------|
```

One line per document, newest last. This is what the next skill reads first.

---

## Telling the user

**Never write silently.** A file the user doesn't know exists is worse than no
file: they will re-ask for the work, and a later skill will find a document
nobody reviewed and treat it as agreed.

**Before writing**, one line naming the path:

> *"Writing this up to `planning/<the-file>.md`."*

If this skill only writes conditionally, say why this warrants a document rather
than an inline answer.

**After writing**, confirm with:

- the **path**, so they can open it
- a **3–5 line summary** — the headline finding and the biggest open item
- **what else changed** — the index line added, or a prior version preserved
- the **suggested next step**, naming the skill and the scope

Never paste the whole document back into chat. Writing it to disk was the point;
repeating it burns the context the file exists to save.
