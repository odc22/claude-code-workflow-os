# Prompt — Session start

A copy-paste opener for beginning (or resuming) a working session with a coding agent. Fill the brackets. It sets the goal, loads continuity, and installs the working discipline up front.

---

```
We're working on <project>. Before writing any code:

1. Read the project instructions (CLAUDE.md / AGENTS.md) and the latest
   handoff (HANDOFF.md or the most recent stage report). Summarize back to
   me, in 3–5 lines: the current goal, what's already done, and the stated
   next step. Don't re-derive the whole project.

2. Verify the last "done" is still true before building on it — re-run the
   relevant check rather than trusting the note.

Today's goal: <one concrete outcome>.

Work under these rules:
- Inspect the actual code/output before changing it; don't guess.
- Keep changes scoped and incremental. Preserve existing behavior unless
  changing it is the goal — if it needs to change, tell me first.
- Verify by observing real behavior, not just a type-check or a passing test
  on an untouched path. Tell me exactly what you ran and saw.
- Work quietly: don't narrate routine steps. Update me only for a decision,
  a blocker, a plan-changing finding, a failed check, or a completed phase.
- Be honest about state: if something failed or is only scaffolded, say so.

Start with step 1 (read + summarize). Don't touch code until I've seen the
summary and confirmed the goal.
```

---

**Notes**
- The "summarize back to me" step is the cheapest way to catch a cold or wrong-headed start before it costs anything.
- Pair with [`implementation-handoff.md`](implementation-handoff.md) to close the session cleanly.
- Rationale for each rule lives in [`docs/agent-workflow-principles.md`](../docs/agent-workflow-principles.md).
