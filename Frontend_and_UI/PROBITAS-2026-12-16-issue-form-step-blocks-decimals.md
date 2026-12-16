# Issue Form `step="1"` Blocks Decimal Input Quantities

**Date:** 2026-12-16
**Project:** PROBITAS
**Environment:** Development (PR #41 / `experimental`)
**Severity:** Medium
**Status:** Resolved

## Summary
In PR #41 (Slices 29–33), the web issue form (`IssueForm.tsx`) set `inputMode="decimal"` on the batch quantity input to match the backend's 3-decimal-place `DecimalField` (`QTY`), but left `step="1"` on `<input type="number">`. Native HTML5 form validation rejected any fractional quantity (e.g. `2.5` L or `12.5` kg) on submit, blocking clerks from issuing partial units.

## Symptoms
- Entering a fractional quantity such as `2.5` in the depot stock quantity field and clicking "Confirm issue" triggers browser native validation failure (`stepMismatch`) and blocks form submission.
- The backend `IssueLineIn` serializer explicitly accepts `DecimalField(**QTY, min_value=Decimal("0.001"))`.

## Environment Details
- **Server/Host:** Local dev / PR #41 (`restk-solutions/ProbitasCo#41`)
- **Services Affected:** `frontend/web` (`growers` feature)
- **Related Components:** `frontend/web/src/features/growers/components/IssueForm.tsx`, `backend/apps/inventory/views/issues.py`
- **Time First Observed:** 2026-12-16 during PR #41 code review

## Investigation Steps

### 1. Initial Diagnosis
Inspected `IssueForm.tsx` alongside `backend/apps/inventory/views/issues.py::IssueLineIn` during the PR #41 review.

### 2. Root Cause Analysis
Checked the `<input type="number">` attributes in `IssueForm.tsx:64-75`:
```tsx
<input
  type="number"
  inputMode="decimal"
  min="0"
  step="1"
  max={b.available}
/>
```
The `−`/`+` stepper buttons handle integer stepping via JS (`step(b.id, ±1, max)`), while the `<input>` itself had `step="1"` which causes HTML5 constraint validation to reject any decimal value.

### 3. Key Findings
- Backend `QTY` allows 3 decimal places (`min_value=Decimal("0.001")`).
- `IssueForm.tsx` advertised `inputMode="decimal"` but constrained the input to integers via `step="1"`.
- Existing unit tests in `Growers.test.tsx` only tested integer quantities (`"2"`, `"100"`, `"200"`).

## Root Cause
Mismatch between HTML5 `<input type="number" step="1">` constraint validation and the backend's 3-decimal-place `DecimalField` quantity contract.

## Prevention / Rule
**Guardrail:** Whenever a web `<input type="number">` sets `inputMode="decimal"` (or binds to a backend `DecimalField` with fractional precision), its `step` attribute must match the backend's decimal precision (e.g. `step="0.001"` for `QTY`) and have a regression test asserting `input.checkValidity() === true` for a fractional value.

This prevents HTML5 constraint validation from silently rejecting valid decimal payloads that the backend serializer accepts.

## Solution

### Immediate Fix
Changed `step="1"` to `step="0.001"` in `frontend/web/src/features/growers/components/IssueForm.tsx` and added a regression test in `frontend/web/src/features/growers/Growers.test.tsx` verifying `2.5` passes `checkValidity()` and submits cleanly. Committed on `experimental` as `519df91`.

### Long-term Fix
Keep `step` aligned with the backend `QTY` precision (`0.001`).

## Prevention
- [x] Code changes required (`519df91`)
- [x] Regression test added (`Growers.test.tsx`)

## Related Issues
- PR #41 review report: `reports/PROBITAS-2026-12-16-pr41-slices-29-33-code-review.md`

## References
- `restk-solutions/ProbitasCo` PR #41, commit `519df91`

---

**Resolved By:** Antigravity (PR #41 code review)
**Time to Resolution:** 10 minutes
