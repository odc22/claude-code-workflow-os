# Prompt — Verification gate

A copy-paste prompt to force real verification before a change is accepted as done. Use it whenever an agent reports completion of anything load-bearing.

---

## Before accepting "done"

```
Before you call this done, verify it by observing real behavior — not a
type-check, not a test that doesn't exercise this path.

Tell me, concretely:
1. What did you actually run or drive? (the exact command / request / flow)
2. What did you observe? (the real output, status, or rendered result)
3. Which edge and failure cases did you check? (empty / invalid / boundary /
   the error path)
4. Did anything nearby regress? (what did you check to be sure it didn't)
5. What is still NOT verified, and why is that acceptable (or not) right now?

If you cannot run it, say so explicitly and list exactly what remains
unverified. Do not report success from compilation or an untouched-path test.
```

---

## For a bug fix specifically

```
First reproduce the bug and show me the failing behavior. Then apply the fix.
Then run the *same* reproduction and show me it now behaves correctly. If you
did not reproduce it first, tell me — a fix for an unreproduced bug is unverified.
```

---

**Notes**
- The point is to make the *absence* of verification visible. "I couldn't run it, here's what's unverified" is a fine answer — a false "all good" is not.
- Full rationale and the verification ladder: [`docs/verification-first-development.md`](../docs/verification-first-development.md).
- Quick checklist version: [`workflow-checklists/verification-checklist.md`](../workflow-checklists/verification-checklist.md).
