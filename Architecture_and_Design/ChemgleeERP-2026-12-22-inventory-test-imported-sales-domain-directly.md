# Inventory's stock-valuation property test imported apps.sales.domain directly, breaking the module-boundary contract

**Date:** 2026-12-22
**Project:** ChemgleeERP
**Environment:** Development (found while splitting open PR #15 into smaller PRs; not yet in production)
**Severity:** Medium
**Status:** Resolved

## Summary
While splitting ChemgleeERP's open PR #15 (4891 lines, 264 files) into six independent/stacked PRs, running
`lint-imports` on the money-invariants slice (ADR 0160) surfaced a real architecture-contract break: the new
Hypothesis property test for stock valuation (`apps/inventory/tests/test_stock_invariants.py`) imported two
functions straight from `apps.sales.domain.rules`, violating the project's own rule that one back-end app may
only reach another through that app's `public.py`. This had not been caught in PR #15 itself because GitHub
Actions CI there was blocked by the same account-level billing failure already logged for PRs #13/#14, so the
author's local checks before pushing evidently didn't include `lint-imports` on this file, or it was run
against a different commit ordering where the import didn't yet exist in isolation.

## Symptoms
`lint-imports` reported 1 broken contract when run against the isolated money-invariants slice:
```
apps.inventory is not allowed to import apps.sales.domain:
- apps.inventory.tests.test_stock_invariants -> apps.sales.domain.rules (l.15)
```
No production symptom — this is a static architecture-boundary check, not a runtime bug.

## Environment Details
- **Server/Host:** N/A (local `lint-imports` run only)
- **Services Affected:** `apps.inventory`, `apps.sales` (backend, test-only import)
- **Related Components:** `apps/inventory/tests/test_stock_invariants.py`, `apps/sales/domain/rules.py`, `backend/kernel/money.py`
- **Time First Observed:** 2026-12-22, while verifying the `split/0160-money-invariants` branch before pushing it

## Investigation Steps

### 1. Initial Diagnosis
Ran the project's standard backend verification (`lint-imports`, `ruff check`, `pytest`) on each split slice
before pushing it, per the repo's own `CLAUDE.md` workflow step 5. The money-invariants slice was the only one
to fail `lint-imports`.

### 2. Root Cause Analysis
`test_stock_invariants.py` needed a proportional-split function and a FIFO-style "take from the latest first"
function to drive its Hypothesis state machine. Both already existed in `apps/sales/domain/rules.py`
(`cumulative_share`, `take_latest_first`) — reused there for sales fulfilment/returns arithmetic — and the
author imported them directly instead of noticing they're generic Decimal math with no sales-specific
business meaning, not something that belongs behind `apps.sales.public`.

```bash
cd backend && lint-imports                                  # 1 broken contract before the fix, 29/29 after
cd backend && ruff check apps/sales/domain/rules.py apps/inventory/tests/test_stock_invariants.py kernel/money.py  # clean
```

### 3. Key Findings
- Both functions are pure, stateless Decimal arithmetic (proportional allocation with exact rounding closure;
  "take what's available in a given order") — not domain/business rules specific to sales.
- `kernel/money.py` already holds every other shared Decimal primitive both apps use
  (`to_decimal`, `round_money`, `round_quantity`, `allocate`, `allocate_by_largest_remainder`), making it the
  obvious existing home rather than a new shared module.
- `apps/sales/tests/test_fulfilment.py` and `apps/sales/tests/test_rule_boundaries.py` both still import these
  two names from `apps.sales.domain.rules` — preserved via a re-export so neither needed to change.

## Root Cause
Two generic allocation helpers were placed in an app-specific domain module (`apps.sales.domain.rules`)
because that's where they were first needed, and a later consumer in a different app (`apps.inventory`)
imported them directly instead of through the owning app's `public.py` — the module-boundary contract has no
exception for "it's just test code" or "it's generic enough," and `lint-imports` is scoped to catch exactly
this.

## Prevention / Rule
**Guardrail:** `lint-imports` (already run via `backend/.importlinter`) is the guardrail — it already covers
this class of violation and caught it correctly. The gap was procedural, not technical: PR #15 was never
verified with `lint-imports` against its final commit ordering before being pushed, because CI (which would
have run it) was blocked by the account's billing failure and no local-equivalent run happened before the
push. **Add `lint-imports` to the pre-push checklist explicitly when CI is known to be down**, rather than
treating CI's absence as "no gate," so an author pushing during a CI outage still gets this check.

## Solution

### Immediate Fix
Moved `cumulative_share` and `take_latest_first` from `apps/sales/domain/rules.py` into `backend/kernel/money.py`
(next to `allocate`/`allocate_by_largest_remainder`, the existing shared-allocation-helpers section).
`apps/sales/domain/rules.py` now imports both from `kernel.money` and re-exports them (via `__all__`) so its
own existing callers and tests needed no change. `apps/inventory/tests/test_stock_invariants.py` now imports
both directly from `kernel.money`.

```bash
cd backend && lint-imports   # 29/29 contracts kept (was 1 broken)
cd backend && pytest apps/sales/tests/test_rule_boundaries.py apps/sales/tests/test_fulfilment.py \
  apps/inventory/tests/test_stock_invariants.py apps/accounting/tests/test_money_invariants.py \
  apps/inventory/tests/test_valuation_boundaries.py apps/sales apps/accounting apps/inventory apps/ledger kernel -q
  # all pass, no regressions
```

### Long-term Fix
None beyond the move — `kernel.money` is the correct permanent home; no further action needed.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry; the split PR (#20) description explains the fix inline
- [x] Code changes required — done (see Immediate Fix)

## Related Issues
- None directly, but the same "CI was down, so local checks substituted" situation as
  `ChemgleeERP-2026-12-17-monthly-statement-pack-date-auth-retry-bugs.md` (PRs #13/#14) and this PR (#15).

## References
- `reports/ChemgleeERP-2026-12-22-pr15-split-into-six.md` (this session's report, covers the full split)
- PR #20 (`split/0160-money-invariants`) on `winstonjthinker/ChemgleeERP`, which carries this fix
- `backend/.importlinter` — the contract definitions `lint-imports` checks

---

**Resolved By:** Claude (session work with tinomupezeni)
**Time to Resolution:** Found and fixed within the same session, before the money-invariants slice was pushed
