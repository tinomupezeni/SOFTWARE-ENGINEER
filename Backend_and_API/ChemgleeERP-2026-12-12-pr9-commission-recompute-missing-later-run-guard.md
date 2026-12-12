# `recompute_run` Missing the Later-Approved-Run Guard That `compute_run` Enforces (ADR 0041)

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** Development (pre-merge code review, PR #9)
**Severity:** High
**Status:** Resolved

## Summary
`compute_run` (`backend/apps/commissions/services/runs.py`) refuses to create a commission run for an earlier period once a later period's run is `APPROVED`/`PUSHED` (ADR 0041: deficit carry-forward means a later run's `carried_in` is baked in at approval and can never be revisited). `recompute_run` lacked the identical guard, so a still-draft earlier run could be freely recomputed even after a later run was approved, silently invalidating what that later run had already carried in.

## Symptoms
- No exception raised; the draft's `carry_out` silently changes after recompute while the already-approved later run's `carried_in` stays stale and immutable.
- A salesperson's deficit is lost or double-counted across periods with no error surfaced anywhere.

## Environment Details
- **Related Components:** `backend/apps/commissions/services/runs.py` (`compute_run`, `recompute_run`)
- **Time First Observed:** 2026-12-12, during `/code-review high` of PR #9

## Investigation Steps

### 1. Initial Diagnosis
Compared `compute_run`'s explicit `later_run_exists` check (`CommissionRun.objects.filter(period__gt=period, state__in=(APPROVED, PUSHED))`) against `recompute_run`, which only called `assert_transition(..., DRAFT)` before `_fill(run)`.

### 2. Root Cause Analysis
`recompute_run` is reachable on any `DRAFT` run regardless of what has happened to later periods since it was computed — the asymmetry between the two entry points for the same underlying mutation (`_fill`, which recomputes `carry_out`).

### 3. Key Findings
- Scenario: P1 computed (draft, deficit carried), P2 computed (carries in P1's `carry_out`) and approved. A late credit note changes P1's base; P1 is still draft, so `recompute_run` succeeds and changes P1's `carry_out` — but P2 is already approved and can never be recomputed to pick up the new figure.

## Root Cause
The later-run guard was added only at the `compute_run` call site, not at the shared mutation (`_fill`) or at `recompute_run`, so the two run-creation paths enforced different invariants for the same ADR 0041 rule.

## Prevention / Rule
**Guardrail:** Any guard protecting an invariant the domain considers mandatory (here, ADR 0041's "no earlier recompute once a later run is immutable") must be asserted once per state-changing entry point that can trigger the same mutation — `compute_run` and `recompute_run` both call `_fill`, so both must carry the same precondition. A code-review checklist item: when two functions share a core mutation, diff their guards.

## Solution

### Immediate Fix
Added the identical `later_run_exists` check to `recompute_run`:
```python
later = CommissionRun.objects.filter(period__gt=run.period, state__in=(APPROVED, PUSHED)).order_by("period").first()
if later is not None:
    raise StateConflict(f"{later.number} ({later.period}) already exists; recomputing {run.number} would change what it carries in.",
                        code="later_run_exists", details={"run": later.number})
```

### Long-term Fix
Added `test_recompute_is_also_refused_once_a_later_run_is_approved` to `backend/apps/commissions/tests/test_runs.py`.

## Prevention
- [x] Code changes applied
- [x] Regression test added

## Related Issues
- Reviewed and fixed as part of PR #9 (`ChemgleeERP` `experimental`, commit `1393537`).

## References
- `ChemgleeERP` commit `1393537` (`experimental`, merged to `main` via PR #9)
- ADR 0041 (`memory-intelligence/decisions/0041-commission-deficit-carry-forward.md` in `ChemgleeERP`)

---

**Resolved By:** Claude Sonnet 5 (code review + fix)
**Time to Resolution:** ~15 minutes
