# PR #2 Code Review — Detergent Manufacturer Discovery Brief

**Date:** 2026-12-11
**Project:** ChemgleeERP
**Type:** Audit (pre-merge code review)
**Status:** Completed

## Summary
Reviewed PR #2 (`experimental` → `main`, 388 files, +28,613/-576) against the
Principal Engineer "Code Review" guide
(`Principal_Engineer/engineering-guides/24. Code Review.md`) before the user
merges it. The PR implements every module in the client's detergent-brief
discovery document: credit balances/advances, payment gateway, website,
tenders, commissions, performance, fleet, facilities, CRM loss
reasons/calendar/email automation, notifications/alerts, and the embedded AI
module. 8 finder agents ran across 3 correctness angles plus reuse,
simplification/efficiency, altitude, and conventions; 18 candidate findings
went through 1-vote verification, yielding 14 confirmed and 2 refuted. The
most severe confirmed issues are concurrency/idempotency gaps in money-moving
code (gateway payouts, transactional email sends) and a few frontend
money/lot-tracking inputs that don't validate before submit.

## Context / Trigger
User asked to review PR #2 before merging to `main`, using the code-review
guide in the `SOFTWARE-ENGINEER` repo.

## Scope
Full diff `origin/main...origin/experimental` (388 files). `gh pr diff 2`
hit GitHub's 300-file diff limit, so the branch was fetched locally and
diffed directly instead — same content, no scope reduction.

Excluded: manual load/concurrency testing, migration lock analysis on a real
Postgres instance, and a line-by-line audit of every new test file (tests
were read only to confirm they exercised the flagged paths, not reviewed
exhaustively on their own).

## Method
Ran `/code-review high` against the full local diff. Multiple finder
subagents searched independently for correctness bugs (3 angles), reuse
gaps, simplification/efficiency issues, and convention violations; a
separate verification pass re-checked each candidate against the actual
code before it counted as confirmed. Two candidates were investigated and
refuted as intentional, ADR-backed behavior rather than bugs.

## Decisions & Findings

### Confirmed (highest severity first)
1. **`accounting/services/advances.py:254`** — `record_gateway_payout`'s
   idempotency check (`filter(reference=...).first()`) has no row lock, and
   the later unique-constrained `create()` has no `IntegrityError` handling
   — unlike the sibling `_record_advance` in the same file. A concurrent
   webhook retry can hit an uncaught `IntegrityError` (500) instead of
   returning the first record as the docstring promises.
2. **`accounting/services/advances.py:258`** — the same function checks
   gross against `gateway_clearing_balance()` with no lock on the
   aggregate; two concurrent legitimate payouts can each pass the check
   against the same stale balance and together overdraw GL account 1030.
3. **`crm/services/email_automation.py:219`** — `process_transactional_emails`
   has a check-then-act race between the `TransactionalSend.exists()` check
   and `send_email()`; the function's own docstring says it's meant to run
   every minute (implying overlap), so a customer can receive a duplicate
   email and the resulting `IntegrityError` is silently swallowed, hiding
   the double-send.
4. **`purchasing/services/orders.py:374`** — `bill_order`'s stock/expense
   variance split uses a flat ratio instead of the `cumulative_part` helper
   already used elsewhere in the same file to keep partial amounts summing
   exactly to the total; repeated partial bills on the same PO line can
   silently skew AVCO stock revaluation by a rounding unit.
5. **`frontend/.../ReceiveModal.tsx:38`** — submit-enable check never
   requires `lot_number` for lot-tracked products, and the "tracked" flag is
   falsy (hiding the lot field) while the product-options query is still
   loading — a receipt can post with no lot number if submitted during that
   window.
6. **`frontend/.../ManufacturingOrderDetailPage.tsx:97`** — same
   loading-state gap: `tracked` defaults to false while products are
   loading, and `ProduceModal` trusts the prop directly, so a production
   batch for a lot-tracked finished product can post with `lot: null`.
7. **`frontend/.../SalesCommandBar.tsx:270`** — `DeliverDialog`'s FEFO lot
   suggestion isn't recomputed when the user edits the delivery quantity
   down, and nothing checks that summed lot quantities match the line
   quantity before submit.
8. **`documents/services/documents.py:179`** — both `documents` and
   `tenders` probe for a `sales_public.record_quotation_event` hook via
   `getattr(..., None)`, but `apps/sales/public.py` never defines it —
   permanently dead code outside tests; quotation-history recording never
   fires.
9. **`crm/services/email_automation.py:406`** — `schedule_campaign` checks
   `template.is_active` only at scheduling time; nothing re-checks it during
   the send loop, so deactivating a template mid-campaign doesn't stop it
   mid-flight.
10. **`frontend/.../TenderDetailPage.tsx:140`** — the "win" modal's
    `awarded_value` input has no decimal validation and isn't gated on
    validity, unlike every other money-input dialog added in this diff
    (`ReceiveModal`, `ProduceModal`, `DeliverDialog`, `BillModal`).

### Lower-severity confirmed (not individually ranked above the cap)
- `accounting/services/advances.py` `refund_advance` validates
  `partner_kind`/`method` *after* calling `post_entry` — currently harmless
  only because the whole function runs inside `@transaction.atomic`.
- `crm/domain/rules.py` hardcodes `DEFAULT_PRICELISTS` discount rates and
  `DEFAULT_CREDIT_LIMIT` as Python constants — violates this repo's
  CLAUDE.md rule that "Rates are configuration, not code."
- `manufacturing/api/views.py` `BomListView.get` switched from returning
  all rows to paginated (first 500) with no frontend paging wired up — low
  impact today since no caller fetches >500 BOM rows yet.
- `ledger/selectors/balances.py` and `accounting/selectors/balances.py`
  maintain two independent, uncross-checked "wrong side of control account"
  calculations (JournalLine-based vs. Invoice/Bill/Advance-based), which
  could silently disagree if a future manual posting isn't also modeled as
  an Invoice/Bill/Advance row.

### Refuted
- Manufacturing `_produce`'s pending-work-order check gated by `closing` —
  intentional, documented partial-batch feature (ADR 0015).
- Inventory `change_lot_status` capability moved from `inv.deliver` to
  `inv.quality` — correctly backed by a role-seed migration re-granting the
  new capability to the same roles that held the old one (ADR 0022).

## Changes Made
None yet — this is a pre-merge review. No code was changed as part of this
report; findings are handed back for the PR author to fix before merge.

## Verification
Review method only (static reading + verification passes); no load/
concurrency tests were run against the flagged race conditions. The PR's
own CI evidence (`lint-imports`, `pytest`, `npm run typecheck/lint/build`)
was not independently re-run as part of this review.

## Follow-ups / Deferred
- PR author should fix findings 1–3 (payout idempotency/locking, email
  double-send) before merge — these touch money and customer communication
  directly.
- Findings 5–7 and 10 (frontend loading-state races, missing validation)
  should be fixed before merge; they're straightforward UI guards.
- Finding 4 (variance-split rounding) and finding 9 (mid-campaign
  deactivation) are correctness bugs but lower urgency — fine as fast-follow
  if the author prefers to merge first.
- The two uncross-checked balance calculations (ledger vs. accounting
  selectors) are worth a follow-up decision record if a discrepancy is ever
  observed in practice — not an immediate blocker.

## References
- Review guide: `Principal_Engineer/engineering-guides/24. Code Review.md`
- PR: `winstonjthinker/ChemgleeERP#2`
- Related ADRs cited in findings: 0015, 0018, 0022, 0025, 0027, 0028
- Project memory: `Project_Memory/ChemgleeERP/MAIN.md`

---

**Completed By:** Claude Sonnet 5
**Duration:** ~20 min (two review passes; first hit GitHub's 300-file diff
limit and was relaunched against the local branch diff)
