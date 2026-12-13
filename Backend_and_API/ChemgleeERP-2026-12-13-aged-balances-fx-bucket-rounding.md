# Aged-balances FX currency buckets didn't sum to the GL total on instalment terms

**Date:** 2026-12-13
**Project:** ChemgleeERP
**Environment:** Development (found during PR #10 code review)
**Severity:** Medium (ADR 0031 invariant violation, reporting accuracy)
**Status:** Resolved

## Summary
`aged()`'s by-currency ageing buckets for a foreign-currency invoice on a
multi-instalment payment term rounded each instalment piece independently,
while the `by_currency[...]['total']` value was set from the exact,
unrounded amount. The rounded buckets could sum to a different total than
the GL total they're supposed to tie to, breaking ADR 0031.

## Symptoms
- For a foreign-currency document split across multiple instalments, the sum
  of the ageing-bucket amounts in that currency didn't exactly equal the
  recorded `total` for that currency — a cent-level discrepancy that
  compounds with more instalments.

## Environment Details
- **Server/Host:** Development
- **Services Affected:** `apps.accounting.selectors.balances.aged`
- **Related Components:** `apps.accounting.services.terms.schedule` (ADR 0046 instalment terms)
- **Time First Observed:** During `/code-review high --comment` pass on PR #10

## Investigation Steps

### 1. Initial Diagnosis
Code-review flagged that `aged()` rounds each piece's foreign-currency amount
independently (`round_money(amount_c_total * piece / amount)`), with no
remainder-absorption step, unlike `schedule()` in `terms.py` which already
has the correct pattern for the same problem in USD.

### 2. Root Cause Analysis
Rounding `N` independently-computed proportional pieces of an amount does
not generally sum back to that amount. `schedule()` already solved this for
the USD pieces by having the last instalment absorb whatever rounding
remainder accumulated; `aged()`'s by-currency buckets never got the same
treatment when instalment terms (ADR 0046) were added.

### 3. Key Findings
- The bug only manifests for instalment-term documents (more than one piece)
  in a non-USD currency — single-instalment documents round exactly by
  construction.
- `schedule()` already had the fix pattern in the codebase; this was a case
  of not applying an existing pattern consistently to a new/adjacent
  computation.

## Root Cause
Independent per-piece rounding of a proportional split, with no remainder
absorption, applied inconsistently with the sibling `schedule()` function
that already solves this correctly for USD.

## Prevention / Rule
**Guardrail:** any function that splits a monetary total into N rounded
pieces must have exactly one piece (conventionally the last) absorb the
rounding remainder, so `sum(pieces) == total` always holds exactly. Add a
property-style test asserting this invariant for any such splitter.

This closes the gap by forcing the by-currency buckets to tie to the GL total
by construction, not by chance of the specific amounts involved.

## Solution

### Immediate Fix
Changed `aged()` to track `allotted_c` cumulatively and have the last piece
take `round_money(amount_c_total - allotted_c)` instead of its own
independent proportional rounding — matching the existing pattern in
`terms.py::schedule()`.

### Long-term Fix
None needed beyond this fix — consider extracting a shared
`split_with_remainder(total, weights)` helper if a third call site needs the
same pattern.

## Prevention
- [x] Code changes required (done, see above)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Found during PR #10 review (`winstonjthinker/ChemgleeERP#10`), merged `2dceb02`.

## References
- Commit `7327fbb` on `experimental`.
- `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md`

---

**Resolved By:** Claude Sonnet 5 (Claude Code)
**Time to Resolution:** Same session as found
