# WP-E: customer/vendor credit balances, unapplied credit application, and refunds — audit, no gap found

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Type:** Audit
**Status:** Completed

## Summary
ProjectFlow task c9586f99 ("Implement customer/vendor credit balances, unapplied credit application, and refunds",
WP-E) asked to handle customer prepayments/overpayments as unapplied credit (apply to later invoices or refund),
vendor debit balances, and accurate aged AR/AP reports. Auditing found this already fully built — end to end, both
backend and frontend — under decision 0025 and ADR 0031/0070/0071, predating this session. No code changes were
made.

## Context / Trigger
Direct continuation of "continue" after the WP-D roles-admin audit, next HIGH-priority item in the ChemgleeERP
backlog.

## Scope
**Included:** verifying every piece the task names (customer advances/overpayments, vendor prepayments, applying
credit to a later document, refunds, aged AR/AP accuracy) against the actual backend models/services/API and
frontend.

**Excluded:** no code changes — nothing was missing.

## Method
Same audit-first approach as the three prior WP-C/D tasks this session: grep every named piece against the code
before assuming a gap, since the backlog descriptions in this project have repeatedly turned out to describe work
already completed in earlier, untracked sessions.

## Decisions & Findings
- **Model:** `apps/accounting/models.py::Advance` (decision 0025) — money received from a customer before an
  invoice, or paid to a vendor before a bill, posts to the partner's control account (1100/2000) so the balance can
  go negative (a customer in credit, a prepaid vendor); `residual` tracks what's still unapplied.
  `AdvanceApplication` (append-only) records each matching against an invoice or bill, with foreign-currency
  handling and a realised exchange gain/loss (ADR 0031), and an idempotency key so a retried apply matches only
  once (ADR 0071).
- **Service (`apps/accounting/services/advances.py`):** `receive_customer_advance`, `pay_vendor_advance`,
  `apply_advance` (manual), `auto_apply_to_invoice`/`auto_apply_to_bill` (automatic on document creation),
  `refund_advance` (with its own idempotency key, ADR 0070), `receive_overpayment`, `hold_vendor_credit`,
  plus payment-gateway payout handling.
- **Aged AR/AP accuracy:** `apps/accounting/selectors/balances.py::aged()` already nets unapplied advances into the
  "current" bucket and the partner's total (a customer in credit shows a negative receivable), and
  `currency_subledgers()` nets them per foreign currency too (ADR 0031) — this was the "accurate aged AR/AP" part of
  the task, and it already existed.
- **API:** `POST /accounting/advances`, `/advances/{id}/apply`, `/advances/{id}/refund`.
- **Frontend:** `frontend/src/modules/accounting/pages/PartnerBalancesPage.tsx` — lists unapplied customer advances
  and vendor prepayments with "Apply" (to an open invoice/bill, partial amount allowed) and "Refund" (with a reason
  and idempotency key) actions, each as its own modal.
- **Test coverage:** 40 tests across `apps/reporting/tests/test_credit_balances.py` and
  `apps/accounting/tests/` matching `advance`/`credit` all pass.

## Changes Made
None — verification pass only, no gap found.

## Verification
- `pytest apps/reporting/tests/test_credit_balances.py apps/accounting/tests/ -k "advance or credit" -q`: 40/40
  passed.
- Frontend code read directly (`PartnerBalancesPage.tsx`, `balancesApi.ts`) confirms apply/refund are real, wired
  flows, not stubs.

## Follow-ups / Deferred
None identified.

## References
- Decision 0025 (advances/credit balances), ADR 0031 (foreign-currency sub-ledgers), ADR 0070/0071 (idempotency)

---

**Completed By:** Claude (session work for tinomupezeni)
**Duration:** ~25 minutes
