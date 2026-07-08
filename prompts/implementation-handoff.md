# Prompt — Implementation handoff (session close)

A copy-paste closer for ending a session so the next one starts warm. Ask for this *before* you run out of context, not after.

---

```
We're wrapping this session. Write a handoff I (or a fresh session) can resume
from cold. Keep it tight but complete — these seven parts, nothing extra:

1. Current goal — what we're trying to achieve right now.
2. Files changed — each file touched and its state (done / in progress /
   needs review).
3. Key decisions — what we chose and *why*, so it won't get reversed.
4. Failed approaches — what we tried that didn't work, so nobody repeats it.
5. Checks run + results — what was verified, how, and the outcome. Be specific
   about what is verified vs. still unverified.
6. Blockers — what's in the way and what's needed to clear it.
7. Next steps — the concrete next action(s), specific enough to start
   immediately.

Write it to HANDOFF.md (overwrite it). Do not inflate progress — if something
is only scaffolded or unverified, say so plainly in the relevant section.
```

---

**Notes**
- If the work was a meaningful chunk, ask for a **stage report** instead (heavier, append-only) — template at [`examples/stage-report.example.md`](../examples/stage-report.example.md).
- The "verified vs. still unverified" split is the part that saves the next session from trusting a claim that doesn't hold. Don't let it get skipped.
- Format reference: [`examples/handoff.example.md`](../examples/handoff.example.md) and [`docs/multi-session-handoffs.md`](../docs/multi-session-handoffs.md).
