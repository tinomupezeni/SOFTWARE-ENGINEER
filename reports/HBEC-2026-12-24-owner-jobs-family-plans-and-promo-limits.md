# Owner's follow-up jobs: family plans and promo code limits

**Date:** 2026-12-24
**Project:** HBEC
**Type:** Feature
**Status:** Completed (PRs #189 and #190 merged to `experimental`; not released or deployed)

## Summary
Built the two jobs the owner left on PR #179: a command that moves families to their right plan, and promo code limits that work.

## Context / Trigger
Payments ignored Admin's settings from 2026-10-17, and promo code uses were never counted.

## Scope
Code and tests only. The command was not run against production and no parent was contacted.

## Method
Tests first, one branch per job. Concurrency was tested on real Postgres.

## Decisions & Findings
- An abandoned payment releases its promo code after 1 hour.
- A late payment always counts, even past the limit, because the payer paid that price.
- Uses are keyed on the student backend's user id, because `user_references` allows duplicates.
- **Linked students count towards the family price** (decided 2026-12-24), the same as children the parent created. Accepting a link now resizes the plan, and the plan of a family the student left.

## Changes Made
- PR #189: `resync_family_plans`; Payments refuses a resize without plans.
- PR #190: `promo_redemptions`, Admin use counts, refusals shown to the payer, three crash fixes.

## Verification
- #189: Payments 108 passed; student backend 1,222 passed.
- #190: Payments 143 passed; Admin 1,318 passed, 2 skipped; affected student and frontend tests passed; payment page checked at 320 and 390 px.
- No real Paynow or ZB payment was made.

## Follow-ups / Deferred
- Deploy, run the dry run, and get the owner's yes before `--apply`.
- The Flutter app has no promo code box.

## References
- `Backend_and_API/HBEC-2026-12-24-payments-reads-expired-records-after-commit.md`
- `Integrations_and_Auth/HBEC-2026-12-24-promo-code-limits-never-counted.md`
- `Integrations_and_Auth/HBEC-2026-12-24-family-resize-falls-back-to-individual.md`

---

**Completed By:** Claude Code
**Duration:** One session
