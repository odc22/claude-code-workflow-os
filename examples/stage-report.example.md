# Stage Report — example

> A filled-in stage report + gate for a fictional project ("Tasks API").
> Copy the structure. See [`docs/verification-first-development.md`](../docs/verification-first-development.md)
> and [`docs/multi-session-handoffs.md`](../docs/multi-session-handoffs.md).

---

# Stage 4 — Due dates & filtering

**Date:** 2026-03-16 · **Branch:** `feat/due-dates` → merged to `main`

## Goal of this stage
Ship optional due dates end-to-end (create/read/update/validate) and let clients filter tasks by due window (`?dueBefore=`, `?dueAfter=`).

## What actually got built
- `dueDate` on the task model, validated on input, returned on output. **Shipped.**
- `GET /tasks?dueBefore=&dueAfter=` filtering. **Shipped.**
- Migration `0007` (nullable `due_date` column), run on local + staging. **Shipped.**
- Docs: `README` API table updated with the new field and query params. **Shipped.**

## How it was verified
- **Rung 2 (tests):** `npm test` green — 3 due-date tests + 4 new filter tests covering both bounds, one bound, and no bounds.
- **Rung 3 (real flow):** drove staging directly — created tasks with and without due dates, filtered by window, confirmed the returned set matched expectations by hand.
- **Rung 4 (edges):** verified invalid date → 400; `dueAfter` later than `dueBefore` → empty set (not an error); absent params → all tasks. All behaved as intended.
- **Rung 5 (regression):** existing tasks-without-due-date flows unchanged; ran the full suite, no prior tests broke.

## Gate — what's frozen vs. carved out
| Item | Frozen this stage | Explicitly NOT frozen |
|---|---|---|
| API contract for `dueDate` | Field name, type (ISO 8601 string), nullability | — |
| Filter query params | `dueBefore` / `dueAfter` names and semantics | Pagination interaction — filtering + pagination not yet tested together |
| Storage | String column, nullable | Whether we move to a native date type later for range-query performance |

**Do not read this gate as a blanket "all done."** Filtering *with pagination* is unverified (see below).

## Deferred / still weak
- **Filtering + pagination together** is unverified. Each works alone; the combination has no test yet. Flagged, not shipped as "known good."
- No load testing on the filter query; fine at current data volumes, revisit if the table grows.

## Next stage should pick up
1. Test and, if needed, fix filtering combined with pagination.
2. Decide on native date storage before range queries get heavier.
3. Recurring-task due dates (untouched so far, larger design needed).
