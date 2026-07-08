# HANDOFF — example

> A filled-in handoff for a fictional project ("Tasks API", a small REST service).
> Copy the structure, not the content. See [`docs/multi-session-handoffs.md`](../docs/multi-session-handoffs.md).

---

**Date:** 2026-03-14 · **Session:** afternoon · **Branch:** `feat/due-dates`

## Current goal
Add optional `dueDate` support to tasks: accept it on create/update, return it on read, and reject invalid dates. Not touching recurring tasks (out of scope this pass).

## Files changed
- `src/models/task.ts` — added `dueDate?: string` (ISO 8601). **Done.**
- `src/routes/tasks.ts` — create & update now read/write `dueDate`. **Done.**
- `src/validation/task.schema.ts` — added date-format validation. **Done.**
- `src/db/migrations/0007_task_due_date.sql` — adds nullable `due_date` column. **Written, applied to local DB, not yet run on staging.**
- `test/tasks.due-date.test.ts` — new tests for valid/invalid/absent dueDate. **Passing.**

## Key decisions
- `dueDate` is **nullable/optional**, not required — existing clients must keep working (preserve behavior). Confirmed with product.
- Stored as ISO 8601 **string**, validated on the way in, rather than a DB date type — keeps the API contract explicit and avoids timezone coercion surprises. Revisit if we need date-range queries.

## Failed approaches (don't repeat)
- Tried validating dates with a hand-rolled regex — rejected valid leap-year dates. Replaced with the existing date parser in `src/lib/dates.ts`. Don't reintroduce the regex.
- Tried storing as a native SQLite date — the driver silently shifted timezones in one test. Reverted to string.

## Checks run + results
- `npm test` → all green, including the 3 new due-date tests.
- Drove the real endpoint (rung 3): `POST /tasks` with a valid `dueDate` → 201 with the date echoed; with `"2026-13-40"` → 400 with a clear error; with no `dueDate` → 201, field omitted. Verified by hand with curl, output looked correct.
- **Not verified:** migration on staging; behavior under the recurring-tasks path (intentionally out of scope).

## Blockers
- Need staging DB access to run migration `0007`. Waiting on ops for credentials.

## Next steps
1. Run migration `0007` on staging once credentials arrive; confirm the column exists and is nullable.
2. Add an integration test that hits the real staging endpoint end-to-end.
3. Then open the PR — do **not** merge before the staging migration is confirmed.
