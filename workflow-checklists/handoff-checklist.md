# Handoff Checklist

Run this at the end of a session so the next one starts warm. Full format: [`docs/multi-session-handoffs.md`](../docs/multi-session-handoffs.md). Worked example: [`examples/handoff.example.md`](../examples/handoff.example.md).

A handoff is complete when all seven are captured:

- [ ] **Current goal** — what we're achieving right now (not the whole project).
- [ ] **Files changed** — each file + its state (done / in progress / needs review).
- [ ] **Key decisions** — the choice *and the why*, so it won't be silently reversed.
- [ ] **Failed approaches** — what was tried and didn't work, so nobody repeats it.
- [ ] **Checks run + results** — what's verified, how, and the outcome; verified vs. unverified made explicit.
- [ ] **Blockers** — what's in the way and what clears it.
- [ ] **Next steps** — concrete enough to start immediately.

Before you finish:
- [ ] Progress is **not inflated** — scaffolds and unverified work are labeled as such.
- [ ] The handoff is written somewhere durable (`HANDOFF.md`, a stage report, or the PR body).
- [ ] Any durable fact worth keeping beyond this thread was added to project memory (see [`docs/project-memory-patterns.md`](../docs/project-memory-patterns.md)).

**Clean-restart trigger:** if two correction attempts on the same problem both failed, don't hand off "keep patching." Hand off the *lesson learned* and recommend a fresh start.
