# Vendor-delivery ranking cast a money-adjacent figure through float()

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Environment:** Development (`master` branch, found via the full backend suite)
**Severity:** Low
**Status:** Resolved

## Summary
Concurrent work (ADR 0124, "Purchasing analytics shows supplier delivery, overdue first") landed a vendor on-time-delivery
ranking in `apps/purchasing/selectors/analytics.py` that cast `median_days_late` through `float()` to build a sort key. The
repo's standing guardrail test, `kernel/tests/test_no_float_money.py::test_money_is_never_a_float`, correctly failed the
full suite after this landed on `master` (merged in from `main` during this session's unrelated work).

## Symptoms
- `pytest -q` (full backend suite) failed one test: `kernel/tests/test_no_float_money.py::test_money_is_never_a_float`,
  reporting `float(` in `apps/purchasing/selectors/analytics.py`.
- No user-facing symptom — the value was only used to order vendors in a ranking, not stored or compared for money
  correctness, so this was caught by the guardrail before it could cause a real float-precision bug.

## Environment Details
- **Server/Host:** n/a (application code)
- **Services Affected:** `apps.purchasing` analytics (vendor on-time-delivery ranking)
- **Related Components:** `apps/purchasing/selectors/analytics.py::_by_vendor` (the sort key builder)
- **Time First Observed:** 2026-12-16, running the full suite after unrelated reporting work

## Investigation Steps

### 1. Initial Diagnosis
Ran the full backend `pytest -q` suite as part of this session's standard verification step; it had passed clean before
this purchasing code landed via an earlier rebase onto `main` this session.

### 2. Root Cause Analysis
```bash
grep -n "float(" backend/apps/purchasing/selectors/analytics.py
git log -1 --oneline -- backend/apps/purchasing/selectors/analytics.py
```
Found `-float(v["median_days_late"] or 0)` inside the `sorted(..., key=...)` call. `median_days_late` had already been
turned into a formatted string (`str(median(days))`) for display, then cast back through `float()` purely to get a
sortable number — the guardrail has no way to tell "this float is for ordering" from "this float is money", by design
(it is a blunt, repo-wide ban, not a type-level opt-out).

### 3. Key Findings
- `statistics.median()` already returns a plain numeric (`int` or `float`) before the `str()` formatting step; the code
  only needed to keep that raw value alongside the formatted string, not reconstruct it from the string.
- No other `float(` usages existed elsewhere in the diff; this was an isolated, one-line issue.

## Root Cause
The sort key recomputed a float from an already-formatted string instead of keeping the median's original numeric value,
tripping the repo's blanket "no float() outside kernel.money" rule — a rule that exists to keep money arithmetic exact,
even though this particular float was never money, only a sort order.

## Prevention / Rule
**Guardrail:** `kernel/tests/test_no_float_money.py::test_money_is_never_a_float` already exists and is exactly what
caught this — no new guardrail needed. The fix itself is the right pattern for any future "I just need to sort by this
money-shaped string" case: keep the pre-formatted numeric value in the dict (under a private key, deleted before
returning) instead of calling `float()` on the formatted string.

## Solution

### Immediate Fix
```python
# apps/purchasing/selectors/analytics.py
out.append({**v, "rate": rate(...), "_median": median(days) if days else 0, "median_days_late": str(median(days)) if days else None})
ranked = sorted(out, key=lambda v: (-v["overdue_now"], -v["late"] / (v["on_time"] + v["late"]), -v["_median"], v["vendor"]))
for v in ranked:
    del v["_median"]
return ranked
```

### Long-term Fix
None needed; this was a one-off.

## Prevention
- [x] Code changes required (keep the raw numeric instead of re-deriving it from a formatted string)
- [x] Existing guardrail test confirmed the fix (full suite green)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Found while verifying `reports/ChemgleeERP-2026-12-16-monthly-statement-pack-wp-c.md`'s work, unrelated to it.

## References
- ADR 0124 (purchasing analytics, supplier delivery)
- `kernel/tests/test_no_float_money.py`

---

**Resolved By:** Claude (session work for tinomupezeni)
**Time to Resolution:** ~10 minutes
