# Verification Checklist

Run this before accepting any non-trivial change as "done." Climb as high as the change warrants; higher rungs subsume lower ones. Full rationale: [`docs/verification-first-development.md`](../docs/verification-first-development.md).

## The ladder
- [ ] **Builds / type-checks.** (Baseline — proves nothing about behavior.)
- [ ] **Tests pass** *and they actually cover the changed path.* Green on an untouched path doesn't count.
- [ ] **Real flow driven.** You invoked the feature for real and observed the output.
- [ ] **Edges checked.** Empty input, invalid input, boundary values, the error path.
- [ ] **Regression checked.** The neighboring behavior you didn't intend to change still works.

## Honesty
- [ ] The report states **exactly what was run and observed** — not "should work."
- [ ] Anything **unverified** is named plainly, with why it's acceptable (or not) to proceed.
- [ ] No scaffold, stub, or TODO is being reported as a finished feature.
- [ ] For a bug fix: the bug was **reproduced first**, then confirmed fixed against the same reproduction.

## Red flags (any of these → not done)
- [ ] "It compiles, so it works."
- [ ] "Tests are green" — but none touch the change.
- [ ] "Everything works now!" with no statement of what was actually exercised.
- [ ] A step was skipped or failed and the report doesn't mention it.
