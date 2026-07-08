# Agent Workflow Principles

A compact set of working rules for building real software with AI coding agents (Claude Code, Codex, and similar). These are the spine of Workflow OS; the other docs elaborate on individual principles.

They are written as **rules for the human and the agent to share.** The most reliable way to apply them is to put them (or a version of them) in your project's instructions file so the agent inherits them every session — see [claude-code-readiness.md](claude-code-readiness.md).

---

## 1. Inspect before you change

Understand the real, current state before editing — read the relevant code, run the thing, look at the actual output. Don't act on assumptions or on what the code *should* say.

- Ask the agent to locate and read the specific files first, then propose a change.
- When a bug is reported, reproduce or observe it before "fixing" it.
- Prefer targeted search (grep, symbol lookup, file maps) over broad re-reading of the whole repo.

**Why:** most bad agent edits come from a confident guess about code the agent never actually looked at.

## 2. Keep changes scoped and incremental

Make small, verifiable changes. Prefer a series of correct, checkable steps over one large speculative rewrite.

- Name the target explicitly ("change function X in file Y"), not the vibe ("clean up the auth stuff").
- Don't default to "tiny patch" thinking when the problem genuinely needs a deeper, still-scoped correction — but do resist scope creep.
- One logical change per commit. It makes review, verification, and rollback sane.

## 3. Preserve existing behavior unless a change is the goal

Preserve current behavior, structure, public interfaces, and data flow unless the task is explicitly to change them.

- If a task seems to *require* changing behavior, the agent should say so and confirm first — not silently alter it.
- Don't let a "refactor" or "cleanup" quietly drop features, rename public APIs, or change outputs.
- Never replace a working thing with a generic rewrite or an empty scaffold.

## 4. Verify, then claim — never the reverse

A change is not done because the agent says it's done. It's done when its behavior has been **observed**. This principle is important enough to have its own doc: [verification-first-development.md](verification-first-development.md).

- "It compiles" and "tests pass" are necessary, not sufficient. Drive the actual flow.
- Report what was verified, what wasn't, and what's still weak — plainly.
- A scaffold is not a feature. Say so when that's all that exists.

## 5. Protect the context window

Long projects live or die by context hygiene. Treat the context window as a scarce, shared resource — see [multi-session-handoffs.md](multi-session-handoffs.md) and [project-memory-patterns.md](project-memory-patterns.md).

- Start unrelated tasks in a clean session rather than dragging stale context along.
- Compact proactively after a clean phase — keep decisions, files changed, results, next steps; drop verbose logs and superseded plans.
- If two correction attempts on the same problem both fail, **stop**, summarize the lesson, and restart clean instead of compounding a confused thread.

## 6. Work quietly, report clearly

Reduce narration, not rigor. Silent, focused work keeps the signal high.

- Don't narrate every routine step ("now reading X", "confirmed", "looks good").
- Send an update when there's a reason: a decision is needed, a blocker appears, a finding changes the plan, verification fails, or a phase completes.
- The **end-of-task report** is the exception — always give it in full: what changed, behavior impact, checks run and results, risks, follow-ups.

## 7. Route the model to the task

Use a capable-but-efficient default for normal implementation, refactors, tests, and UI. Reserve your strongest reasoning for architecture decisions, hard debugging, and major direction calls.

- Plan hard problems with the stronger model, then execute the mechanical parts with the efficient one.
- Don't spend premium reasoning on mechanical edits; don't spend a cheap model on a load-bearing design decision.

## 8. Ask before major direction changes

For big forks — architecture, data model, a rename that ripples, anything hard to reverse — present options and get a decision **before** building.

- For small ambiguities, take the reasonable best-effort path and let the human redirect. Don't over-ask.
- The test: *if I guess wrong here, how expensive is the undo?* Expensive undo ⟶ ask first.

## 9. Be honest about state

The fastest way to lose trust in an agent-assisted project is fake progress.

- If something failed or was skipped, say so directly.
- Don't present intentions as accomplishments.
- Surface contradictions (the spec says X, the code does Y) instead of smoothing them over.

---

### Using these principles

- **Adopt them into your project instructions** so they're automatic (see [claude-code-readiness.md](claude-code-readiness.md)).
- **Turn them into gates** at phase boundaries (see [verification-first-development.md](verification-first-development.md)).
- **Carry them across sessions** via handoffs and memory (see [multi-session-handoffs.md](multi-session-handoffs.md) and [project-memory-patterns.md](project-memory-patterns.md)).

They are conventions, not law. Adapt them to your project and your agent — but adapt deliberately, not by forgetting them mid-session.
