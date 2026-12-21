# Stock-take count-sheet submission validated the request body before checking capability

**Date:** 2026-12-22
**Project:** ChemgleeERP
**Environment:** Development (found via code review of open PR #15 before merge; not yet in production)
**Severity:** Medium
**Status:** Resolved

## Summary
A guide-driven code review (using the SOFTWARE-ENGINEER repo's own `24. Code Review.md` checklist instead
of the `/code-review` skill) of open PR #15 found that `CountSheetView.post` (ADR 0156, stock take) fully
validated an untrusted request body — and would echo back its validation errors — before any capability
check ran. The capability check existed, but only inside `submit_count_sheet()`, after validation. This is
the same "validate before authorize" ordering bug already found and fixed once before, in PR #13
(`ChemgleeERP-2026-12-17-monthly-statement-pack-date-auth-retry-bugs.md`).

## Symptoms
None observed in production — caught during review before the PR split/merge, not reported by a user.

## Environment Details
- **Server/Host:** N/A (pre-merge, local review only)
- **Services Affected:** `apps.inventory` (stock take feature, backend)
- **Related Components:** `apps/inventory/api/views.py` (`CountSheetView.post`), `apps/inventory/services/count_sheets.py`
- **Time First Observed:** 2026-12-22, during a guide-driven review of PR #15, before it was split into PRs #16–#21

## Investigation Steps

### 1. Initial Diagnosis
User asked for PR #15 to be reviewed against the org's own Principal Engineer code-review guide rather than
the generic `/code-review` skill, since the guide has an explicit Security/Authorization gate. `CountSheetView.get`
calls `require_capability(request.user, "inv.deliver")` as its first line; `CountSheetView.post` did not.

### 2. Root Cause Analysis
```python
def post(self, request):
    data = CountSheetInput(data=request.data)
    data.is_valid(raise_exception=True)      # validates and can echo field errors back to the caller
    v = data.validated_data
    result = submit_count_sheet(actor=request.user, ...)   # require_capability runs *inside* this call
    return Response(result, status=201)
```
`submit_count_sheet()` does call `require_capability(actor, "inv.deliver")` as its own first line, so no
unauthorized mutation could actually complete — but an unauthorized caller's full payload was validated,
and any validation errors in it (which can reveal field names, formats and constraints) were returned,
*before* the system ever checked whether that caller was allowed to touch the endpoint at all.

### 3. Key Findings
- The `GET` handler on the same view class follows the correct order (capability check first); only the
  `POST` handler was affected.
- This is a repeat of the same class of bug found in PR #13: a capability check that exists, but runs after
  input validation instead of before, in a newly-added view.

## Root Cause
`CountSheetView.post` relied entirely on the service-layer capability check instead of also checking at the
view boundary first, so request validation happened before authorization on this one endpoint.

## Prevention / Rule
**Guardrail:** A conventions test asserting that every `APIView` method whose body calls a service function
also contains a `require_capability(...)` call (or an equivalent guard decorator) before the first use of
`request.data` — run via a simple AST/regex check in CI, not a human reviewing each new view by eye, since
this exact pattern has now slipped through twice.

This closes the gap because the root cause both times was a *convention* (check capability first) that
existed everywhere else in the file but wasn't enforced mechanically, so a new view could silently omit it.

## Solution

### Immediate Fix
Added `require_capability(request.user, "inv.deliver")` as the first line of `CountSheetView.post`, matching
`GET` and the fix already applied to PR #13's views.

```python
def post(self, request):
    require_capability(request.user, "inv.deliver")
    data = CountSheetInput(data=request.data)
    ...
```

### Long-term Fix
Add the AST/regex convention check described above to backend CI so a future new view can't reintroduce this
ordering mistake.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [ ] Documentation to update — none beyond this entry
- [x] Code changes required — done (see Immediate Fix)

## Related Issues
- `ChemgleeERP-2026-12-17-monthly-statement-pack-date-auth-retry-bugs.md` — the first occurrence of this
  exact pattern, in PR #13

## References
- `reports/ChemgleeERP-2026-12-22-pr15-split-into-six.md` (this session's report, covers the full split)
- PR #17 (`split/0156-stock-take`) on `winstonjthinker/ChemgleeERP`, which carries this fix

---

**Resolved By:** Claude (session work with tinomupezeni)
**Time to Resolution:** Found and fixed within the same review session, before the stock-take slice was pushed
