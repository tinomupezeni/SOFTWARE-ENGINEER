# Fleet `vehicle-costs` Fails CI's `backend (postgres)` Job Only: Decimal Scale Differs by Database Backend

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** CI (GitHub Actions, `backend (postgres)` job) — passed locally on SQLite
**Severity:** High
**Status:** Resolved

## Summary
`vehicle_costs` (`backend/apps/fleet/selectors/fleet.py`) used the raw `Sum("distance")` aggregate (over a `DecimalField` with `decimal_places=1`) directly as `distance_km` without normalizing it. `Sum()` over a 1-dp column renders its Decimal scale differently per database backend — `str()` gives `"200"` on SQLite but `"200.0"` on PostgreSQL — so the fixed-string assertions in `test_cost_per_vehicle_ties_fuel_to_the_postings` (and the derived `cost_per_km`/`litres_per_100km`) passed on SQLite but failed CI's `backend (postgres)` job.

## Symptoms
- `pytest` green locally (SQLite default) and in CI's `backend (sqlite)` job.
- CI's `backend (postgres)` job failed: `AssertionError: ... At index 3 diff: '200.0' != '200'` in `apps/fleet/tests/test_fleet.py::test_cost_per_vehicle_ties_fuel_to_the_postings`.
- PR mergeable state showed `dirty`/`CONFLICTING` transiently as a side effect of GitHub recomputing state after each push — unrelated to the actual CI failure, which was this decimal-formatting bug.

## Environment Details
- **Related Components:** `backend/apps/fleet/selectors/fleet.py` (`vehicle_costs`), `backend/apps/fleet/models.py` (`Trip.distance`, `ODOMETER_FIELD` = 1 dp)
- **Time First Observed:** 2026-12-12, GitHub Actions run `48955902721` on PR #9 after pushing the code-review fix commits

## Investigation Steps

### 1. Initial Diagnosis
`gh run view --job --log-failed` showed the exact assertion diff (`'200.0' != '200'`) only in the Postgres job; the SQLite job and local runs were unaffected.

### 2. Root Cause Analysis
Traced `distance_km` back to `distance.get(v.pk) or ZERO` where `distance = dict(Trip.objects.filter(...).annotate(t=Sum("distance")).values_list("vehicle_id", "t"))` — no rounding/normalization applied before the value is `str()`-ed into the API response, unlike `fuel_cost`/`service_cost` which both go through `round_money`.

### 3. Key Findings
- Reproduced by spinning up a real `postgres:17-alpine` container locally (`docker run ... postgres:17-alpine`, `CHEMGLEE_TEST_PG=1 pytest apps/fleet/tests/`) rather than trusting SQLite alone — confirmed the failure, then confirmed the fix, against the actual production database engine.
- `kernel.money.normalize(value, min_places, max_places)` already exists and is used elsewhere in the codebase precisely for this "round then drop trailing zeros but keep a floor" presentation rule (ADR 0018).

## Root Cause
A `Sum()` aggregate's Decimal scale is backend-dependent for the same underlying stored values, and the code presented that aggregate directly (`str(km)`) instead of running it through the project's existing decimal-presentation normalizer.

## Prevention / Rule
**Guardrail:** Every value built from a `Sum()`/`Avg()` aggregate over a `DecimalField` that is `str()`-ed into an API response must go through `kernel.money.normalize` (or `round_money`/`round_quantity`) before being returned — never trust an aggregate's native Decimal scale to be presentation-ready or backend-stable. CI already runs both `backend (sqlite)` and `backend (postgres)` jobs specifically to catch this class of bug; this is a reminder that a green SQLite run alone is not sufficient signal before pushing.

## Solution

### Immediate Fix
```python
from kernel.money import ZERO, normalize, round_money
...
# normalize: Sum() on a 1-dp column renders its scale differently per DB backend ("200" on SQLite, "200.0" on Postgres)
f, s, km = round_money(fuel.get(v.pk) or ZERO), round_money(service.get(v.pk) or ZERO), normalize(distance.get(v.pk) or ZERO, 0, 1)
```

### Long-term Fix
Verified against a real `postgres:17-alpine` container (not just CI) before pushing: `48 passed` on `apps/fleet/tests/` with `CHEMGLEE_TEST_PG=1`.

## Prevention
- [x] Code changes applied
- [x] Verified against real PostgreSQL locally before push (not just SQLite)

## Related Issues
- Found while verifying PR #9 after the initial round of code-review fixes; same PR, separate commit (`6f49d10`).

## References
- `ChemgleeERP` commit `6f49d10` (`experimental`, merged to `main` via PR #9)
- GitHub Actions run `48955902721` (failing), subsequent green run after the fix

---

**Resolved By:** Claude Sonnet 5
**Time to Resolution:** ~25 minutes (including spinning up a local Postgres container to verify)
