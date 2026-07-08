# Project Memory — example notes

> Concrete, one-fact-per-note memories for the fictional "Tasks API" project,
> plus the index that points to them. Copy the *shape*.
> See [`docs/project-memory-patterns.md`](../docs/project-memory-patterns.md).

---

## The index (`MEMORY.md`)

One line per note — a title and a hook. This is what gets scanned for relevance.

```
# Memory Index
- [Money is integer cents](money-integer-cents.md) — never introduce a float money field
- [Owner prefers small PRs](owner-prefers-small-prs.md) — one logical change per PR, ask before sweeping refactors
- [Staging DB access](staging-db-access.md) — how to get creds; who owns them
- [Dates stored as ISO strings](dates-iso-strings.md) — why we avoided native date columns
```

The index holds pointers only — never the fact content itself.

---

## Example note — type: project

```markdown
---
name: money-integer-cents
description: All monetary values are integer cents, never floats
type: project
---

All money in Tasks API is stored and computed as **integer cents**.

**Why:** in v1, float dollars accumulated rounding error and invoice totals
drifted by a cent or two — support tickets followed.

**How to apply:** never add a float money field or do float math on money.
New money fields are integer cents; format to dollars only at the display edge.
Related: [[dates-iso-strings]] (same "explicit primitive at the boundary" idea).
```

## Example note — type: feedback

```markdown
---
name: owner-prefers-small-prs
description: Keep PRs to one logical change; ask before sweeping refactors
type: feedback
---

The project owner wants **small, focused PRs** — one logical change each.

**Why:** big mixed PRs are hard to review and risky to roll back; a bad
experience with a 40-file "cleanup" PR that hid a behavior change.

**How to apply:** split unrelated changes into separate PRs. Before any
sweeping refactor or rename, ask first and describe the blast radius.
```

## Example note — type: reference

```markdown
---
name: staging-db-access
description: How to get staging DB credentials and who owns them
type: reference
---

Staging DB credentials come from the ops team via the internal secrets
manager (not committed anywhere — see [[money-integer-cents]] project rules
on never committing secrets... actually that's SECURITY, but same spirit).

**How to apply:** request access in the #ops channel; credentials are
short-lived. Never paste them into code, issues, or memory.
```

---

## What these examples deliberately do

- **One fact per note**, small and nameable.
- **The *why* is written down**, so decisions don't get silently reversed.
- **Typed** (project / feedback / reference) so recall is targeted.
- **Linked** (`[[other-note]]`) into a small web.
- **No secrets** — the staging-access note describes *how to get* creds, never the creds themselves.
