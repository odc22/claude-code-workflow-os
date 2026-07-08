# Project Memory Patterns

A handoff carries *this* thread of work forward. **Project memory** carries facts that outlive any single thread — the constraints, decisions, and hard-won gotchas that should never have to be rediscovered.

Done well, memory makes an agent-assisted project accumulate knowledge instead of forgetting it every `/clear`. Done badly, it becomes noise that costs context and misleads.

---

## Two layers of memory

Most projects want both:

### 1. Durable project instructions (always loaded)
A file the agent reads **every session** — commonly `CLAUDE.md`, `AGENTS.md`, or similar. This holds the stable, load-bearing facts:
- How to build, run, and test the project.
- Architecture and directory conventions the agent must respect.
- Hard constraints ("never touch the `legacy/` folder", "all money values are integer cents").
- The working principles you expect (link to or inline [agent-workflow-principles.md](agent-workflow-principles.md)).

Keep it **tight**. Everything in it is paid for on every session. If it's not load-bearing, it doesn't belong here — put it in the second layer.

### 2. Recallable fact memory (loaded when relevant)
A store of individual facts, each recalled only when it's relevant to the task. This holds the long tail: specific decisions, preferences, dead ends, external references. It grows over time without bloating every session.

The patterns below are mostly about this second layer.

## One fact per note

Store each memory as **one small note about one thing**, not a growing catch-all document.

- Small notes are easy to recall precisely, update, and delete when they go stale.
- A giant "notes.md" is impossible to keep true — parts rot, and you can't trust any of it.

Give each note a short, descriptive name and a one-line summary of what it's about, so relevance is obvious at a glance.

## Classify by type

A simple type system keeps memory useful. A practical set:

- **user** — who you're working with: their role, expertise, preferences, how they like work done.
- **feedback** — guidance and corrections on *how to work* ("always run the smoke test before saying done"). Include the **why**, and how to apply it.
- **project** — ongoing goals, constraints, and decisions not derivable from the code or git history. Convert relative dates to absolute ("next Friday" → the actual date).
- **reference** — pointers to external resources: dashboards, tickets, docs, URLs.

Types make recall targeted and make it obvious what a note is for.

## Write the *why*, not just the *what*

A decision without its rationale gets silently reversed the next time it's inconvenient. For feedback and project notes especially, capture:
- **What** the fact/decision is.
- **Why** it holds.
- **How to apply** it in practice.

"We use integer cents for money" is weak. "We store money as integer cents **because** float rounding corrupted totals in v1; **apply** by never introducing a float money field" is durable.

## Link related facts

Let notes reference each other by name. A small web of linked facts is far more useful than a flat pile — recalling one pulls in its neighbors, and links mark where a fact *should* exist even before you've written it.

## Keep an index

Maintain a one-line-per-note **index** (e.g. `MEMORY.md`) — a title and a hook for each memory. This is what gets scanned to decide what's relevant. The index holds pointers only; never let memory *content* leak into the index.

## What NOT to store

Memory is expensive when it's wrong or redundant. Don't store:

- **Anything the repo already records** — code structure, past fixes, git history, what's in `CLAUDE.md`. If you can derive it by looking, don't duplicate it (it'll drift out of sync).
- **One-conversation trivia** — details that only mattered for a single task.
- **Secrets** — never. Not tokens, keys, passwords, or credentials. Memory is not a vault.
- **Guesses stated as facts** — if it's uncertain, either verify it first or mark it as tentative.

If you're asked to "remember" something the code already records, the useful move is to ask *what was non-obvious about it* and store **that** instead.

## Keep memory true

Memory reflects what was true **when it was written**. It rots.

- Before relying on a note that names a specific file, function, or flag, **confirm it still exists.**
- When a fact changes, **update the note** — don't add a contradicting second note.
- When a fact turns out to be wrong, **delete it.** A wrong memory is worse than no memory.
- Prefer updating an existing note over creating a near-duplicate.

## A minimal setup you can copy

1. Create a project instructions file (`CLAUDE.md` / `AGENTS.md`) with build/run/test commands, hard constraints, and your working principles.
2. Create a `MEMORY.md` index (or use your agent's built-in memory).
3. Add facts as one-per-note, typed, with the *why*, as they come up.
4. At session start, glance at the index; at session end, record any durable new fact.
5. Periodically prune: delete stale notes, merge duplicates, verify the load-bearing ones.

See [`examples/project-memory.example.md`](../examples/project-memory.example.md) for concrete notes.

---

**Related:** [multi-session-handoffs.md](multi-session-handoffs.md) (per-thread continuity) and [claude-code-readiness.md](claude-code-readiness.md) (getting the instructions file right).
