# test_oee helper assumed only MIX/QC are ever listed

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Environment:** Development (backend test suite)
**Severity:** Low
**Status:** Resolved

## Summary
`apps/manufacturing/tests/test_effectiveness.py::test_planned_time_comes_from_each_centres_staffed_shifts_and_working_days`
calls `test_oee_is_availability_times_performance_times_quality(p)` directly as a plain helper, after installing
default shifts for every work centre in the `plant` fixture (including `FILL`, which the fixture comments say is
"idle: not listed"). The reused helper asserted an exact set `{"MIX", "QC"}` of listed work centres, which broke
once shifts existed, because `effectiveness()` correctly starts listing any staffed-but-idle centre too.

## Symptoms
- `pytest -q` on the full backend suite failed with `AssertionError: assert {'FILL', 'MIX', 'QC'} == {'MIX', 'QC'}`.
- The failure only appeared when the full suite (or at least that test file) ran — the standalone
  `test_oee_is_availability_times_performance_times_quality` test passed fine on its own, since no shifts are
  installed in that scenario.

## Investigation Steps

### 1. Initial Diagnosis
Ran the full suite (`pytest -q`) while verifying an unrelated change (ChemgleeERP WP-A lot-tracking task); this
failure was pre-existing and unrelated to that change.

### 2. Root Cause Analysis
Read `test_effectiveness.py` and `apps/manufacturing/selectors/effectiveness.py`. The selector lists a work centre
if it ran, was stopped, **or** has `planned_minutes > 0` (i.e. is staffed on a working day) — by design, so an idle
but staffed centre shows 0 % utilisation rather than disappearing. The helper's own test two lines later even
asserts this is correct (`rows["FILL"]["utilisation"] == "0.0"`). The bug was in the helper's exact-set assertion,
not in the selector.

### 3. Key Findings
- `effectiveness()`'s "list idle-but-staffed centres" behaviour (ADR 0053) is intentional and separately tested.
- The helper function was written assuming it only ever runs in a fixture with no shifts installed, which broke
  when a *different* test reused it after calling `install_default_shifts()`.

## Root Cause
A test function used as a plain helper by another test carried an assumption (no shifts installed) that the second
test's own setup violated.

## Prevention / Rule
**Guardrail:** when a test function is reused as a helper by another test, its assertions must not depend on global
state (shifts, feature flags, fixtures) that only *some* callers establish — assert the specific values the helper
exists to check, not the exact shape of unrelated collections.

Loosening the assertion to `{"MIX", "QC"} <= set(rows)` keeps the helper's real contract (MIX and QC's computed OEE
figures) while no longer assuming it is the only source of rows in the window.

## Solution

### Immediate Fix
Changed `assert set(rows) == {"MIX", "QC"}` to `assert {"MIX", "QC"} <= set(rows)` in
`apps/manufacturing/tests/test_effectiveness.py`.

```bash
cd backend && pytest apps/manufacturing/tests/test_effectiveness.py -q   # 5 passed
cd backend && pytest -q                                                   # full suite green
```

### Long-term Fix
None needed beyond the one-line assertion change; no production code was wrong.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [ ] Documentation to update — none
- [x] Code changes required — done (see Immediate Fix)

## Related Issues
Found while verifying `Project_Memory/ChemgleeERP` WP-A task "Implement lots phase 2: expiry, FEFO picking, and
recall genealogy (ADR 0014)" — see
`reports/ChemgleeERP-2026-12-15-demo-lot-tracking-wp-a-lots-phase-2.md`.

## References
- `backend/apps/manufacturing/selectors/effectiveness.py`
- `backend/apps/manufacturing/tests/test_effectiveness.py`
- ADR 0053 (planned time / utilisation)

---

**Resolved By:** Claude (session with user)
**Time to Resolution:** ~15 minutes once found
