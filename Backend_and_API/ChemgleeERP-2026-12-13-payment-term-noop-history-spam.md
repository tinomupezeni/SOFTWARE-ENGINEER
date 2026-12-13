# Re-setting a customer's unchanged payment term still wrote a history line and republished the event

**Date:** 2026-12-13
**Project:** ChemgleeERP
**Environment:** Development (found during PR #10 code review)
**Severity:** Low (nit — noise, not correctness)
**Status:** Resolved

## Summary
`set_customer_payment_term` had no no-op guard: calling it with the term code
the customer already had still wrote a "Payment term X → X" history line and
republished the domain event, unlike the sibling setters (`set_oee_target`,
`set_work_center_schedule`) added in the same PR, which both guard against
redundant writes.

## Symptoms
- Re-saving a customer record with the same payment term produced a spurious,
  no-information history entry and an extra event publish.

## Environment Details
- **Server/Host:** Development
- **Services Affected:** `apps.accounting.services.terms.set_customer_payment_term`
- **Related Components:** `set_oee_target`, `set_work_center_schedule` (ADR 0050/0053, same PR)
- **Time First Observed:** During `/code-review high --comment` pass on PR #10

## Investigation Steps

### 1. Initial Diagnosis
Code-review noted the inconsistency directly: two sibling setters added in
the same PR had a no-op guard; this one didn't.

### 2. Root Cause Analysis
Simple omission — the guard pattern existed elsewhere in the same change set
but wasn't applied here.

### 3. Key Findings
- Not a correctness bug (no wrong state), but pollutes document history with
  no-op entries and triggers unnecessary event-subscriber work on every
  redundant save.

## Root Cause
Missing no-op guard, inconsistent with sibling setters in the same PR.

## Prevention / Rule
**Guardrail:** any "set X" service function that records history/publishes
events should compare the new value to the current value first and return
early on no change. Code review checklist item: when adding a new setter,
check it against existing sibling setters for this exact guard.

## Solution

### Immediate Fix
```python
before = current.term.code if current and current.term_id else "payment days"
if before == term.code:
    return current
if current is None:
```

### Long-term Fix
None needed.

## Prevention
- [x] Code changes required (done, see above)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Found during PR #10 review (`winstonjthinker/ChemgleeERP#10`), merged `2dceb02`.

## References
- Commit `5b561b3` on `experimental`.
- `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md`

---

**Resolved By:** Claude Sonnet 5 (Claude Code)
**Time to Resolution:** Same session as found
