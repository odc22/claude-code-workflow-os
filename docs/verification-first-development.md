# Verification-First Development

The single highest-leverage habit for AI-assisted work: **a change is not done until its behavior has been observed.** Not asserted, not compiled, not "should work" — observed.

Agents are optimistic narrators. They will happily report success from a scaffold, a passing type-check, or a test that never exercised the real path. Verification-first development is the discipline that closes that gap.

---

## The core rule

> Done = *I drove the actual behavior and saw the expected result.*

Everything else — "it compiles", "the tests are green", "the code looks right" — is **evidence**, not proof. Useful, necessary, but not the finish line.

## The verification ladder

Climb as high as the change warrants. Higher rungs subsume lower ones.

1. **It builds / type-checks.** Baseline. Catches nothing about behavior.
2. **Unit tests pass.** Good — *if* they cover the path you changed. Green tests on an untouched path prove nothing about your change.
3. **The real flow runs.** You actually invoked the feature — hit the endpoint, clicked the button, ran the command — and observed the output.
4. **Edge and failure cases behave.** Empty input, wrong input, the error path, the boundary. The interesting bugs live here.
5. **The regression surface is checked.** The thing you changed didn't break the thing next to it.

For a trivial change, rung 1–2 may be enough. For anything load-bearing, you owe rung 3 at minimum.

## What "observe the behavior" means in practice

Match the verification to the change:

- **API / backend:** call the endpoint (curl, a script, the client) and read the actual response and status — don't just run the unit test.
- **UI:** render it and look at it. Screenshot before/after for visual changes. Click through the flow, don't just check that the component mounts.
- **CLI / script:** run it with real arguments and inspect stdout, exit code, and side effects.
- **Data / migration:** check row counts, spot-check records, confirm the *values* moved — not just that the migration "ran."
- **Bug fix:** reproduce the bug first, apply the fix, confirm the *same* reproduction now behaves.

If you can't drive it, say so, and say what verification is still missing.

## Anti-patterns to name and reject

- **Scaffold-as-feature.** An empty function, a stubbed component, a TODO-filled module reported as "implemented."
- **Green-but-untested-path.** Tests pass because they don't touch your change. Coverage theater.
- **Compiles-therefore-works.** Type-checking is not behavior.
- **Assumed reproduction.** "Fixed" a bug that was never actually reproduced, so nobody knows if it's fixed.
- **Silent skip.** A step was skipped or failed and the report doesn't mention it.
- **Optimistic summary.** "Everything works now!" with no statement of what was actually exercised.

When you see these, call them by name. A shared vocabulary makes them easy to reject in review.

## Gates: verification at phase boundaries

For multi-stage work, put an explicit **gate** between phases. A gate is a short, honest answer to: *what did we verify, and what's still unproven?*

A gate should state:
- What was built in this phase.
- **How it was verified** (which rung, what was actually run/observed).
- What is explicitly **not** yet verified, and why that's acceptable (or not) to proceed.
- Any risk being accepted by moving on.

Don't tick a gate checklist as one blanket "yes." Break it down — freeze what's genuinely proven, and flag what's merely "approved in direction" but not verified. Honest carve-outs beat a rubber stamp. See [`examples/stage-report.example.md`](../examples/stage-report.example.md) for a worked gate.

## Asking an agent to verify (prompt shape)

Weak: *"Implement feature X and make sure it works."*

Strong:
> Implement X. Then **verify by actually running it**: [the concrete flow]. Show me the real output. If you cannot run it, say so and tell me exactly what remains unverified. Do not report success from a type-check or a test that doesn't exercise this path.

The [`prompts/verification-gate.md`](../prompts/verification-gate.md) template makes this reusable.

## Reporting honestly

The end-of-task report is where verification becomes trust. Always include:

- **What changed** (files, behavior).
- **What was verified and how** — the concrete thing you ran and saw.
- **What is unverified or weak** — stated plainly, not buried.
- **Risks and follow-ups.**

"This part works, I ran it and saw the right output; this other part is scaffolded and unverified" is a *good* report. A confident "all done!" that hides an unrun path is a bad one, even when the code happens to be correct — because next time it won't be, and you'll have no way to tell.

---

**Companion checklist:** [`workflow-checklists/verification-checklist.md`](../workflow-checklists/verification-checklist.md).
