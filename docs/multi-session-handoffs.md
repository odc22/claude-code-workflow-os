# Multi-Session Handoffs

Long projects don't run in one session. Context windows fill, days pass, tasks switch, and sometimes a different person (or a fresh agent) picks the work back up. **The handoff is the seam where continuity is won or lost.**

A good handoff lets the next session start *warm* — knowing the goal, what's done, what was tried and failed, and what to do next — without re-deriving or contradicting earlier work.

---

## The problem a handoff solves

Without a deliberate handoff, the next session:
- Re-reads everything and rebuilds a partial, lossy mental model.
- Repeats approaches that already failed (because nobody wrote down that they failed).
- Contradicts earlier decisions (because the *why* was never recorded).
- Re-verifies things that were already verified, or — worse — assumes they still hold when they don't.

The cost compounds the longer a project runs. Handoffs are the cheap insurance.

## What a handoff must carry

Keep it short but complete. A strong handoff answers seven questions:

1. **Current goal** — what we're trying to achieve *right now* (not the whole project).
2. **Files changed** — what's been touched this stretch, and the state of each (done / in progress / needs review).
3. **Key decisions** — choices made and the *why*, so they're not silently reversed.
4. **Failed approaches** — what was tried and didn't work, so nobody burns time repeating it.
5. **Checks run + results** — what was verified, how, and the outcome.
6. **Blockers** — what's in the way, and what's needed to clear it.
7. **Next steps** — the concrete next action(s), specific enough to start immediately.

That's the whole format. See [`examples/handoff.example.md`](../examples/handoff.example.md) for a filled-in version, and [`workflow-checklists/handoff-checklist.md`](../workflow-checklists/handoff-checklist.md) for a quick version.

## Where the handoff lives

Pick one and be consistent:

- **A `HANDOFF.md` at the repo root** — simplest; overwrite it at the end of each session. Good for solo work.
- **Dated stage reports** (e.g. `docs/reports/STAGE_07.md`) — an append-only trail. Good when history matters or a team is involved.
- **The commit/PR body** — for small, self-contained changes, a good commit message *is* the handoff.

The best choice is the one you'll actually keep up to date. A slightly worse format used consistently beats a perfect one used once.

## Stage reports

For meaningful chunks of work, a **stage report** is a heavier handoff that doubles as a durable record. It captures, for one stage:

- What the stage set out to do.
- What actually got built.
- How it was verified (see [verification-first-development.md](verification-first-development.md)).
- What's deferred or still weak.
- What the next stage should pick up.

Stage reports are worth the few minutes they cost: they make progress legible, they're the raw material for project memory, and they make it obvious when "progress" was actually just motion. Template: [`examples/stage-report.example.md`](../examples/stage-report.example.md).

## Compaction discipline

When a session's context grows large, compact it *deliberately* rather than letting it degrade or truncate arbitrarily.

**Keep:** current goal, files changed, key decisions, failed approaches to avoid, checks/tests run and their results, blockers, next steps.

**Drop:** verbose logs, superseded plans, resolved back-and-forth, dead-end exploration that's already been summarized into a "failed approach" line.

Compact proactively *after a clean phase*, not only when you hit the limit — a clean phase boundary is exactly the right place to write the handoff and reset.

## The clean-restart rule

If two correction attempts on the same problem both fail, **stop.** Do not keep patching a confused thread — confusion compounds.

Instead:
1. Write down the lesson: what the problem actually is, what was tried, why it failed.
2. Start a fresh session with that summary as the starting context.

A clean restart with a good summary almost always beats a fourth attempt inside a polluted context.

## Resuming from a handoff

When picking work back up:
1. **Read the handoff first**, before touching code.
2. **Verify the stated "done" is still true** — re-run the check, don't just trust the note. State can drift between sessions.
3. **Honor the recorded decisions and failed approaches** — or explicitly revisit one if you have new information, and say so.
4. **Start from "next steps."**

---

**Related:** durable, cross-session facts belong in [project-memory-patterns.md](project-memory-patterns.md); a handoff is for *this* thread of work, memory is for facts that outlive it.
