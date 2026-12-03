# Retire the customer-facing checkout/payment write path (Plan B, ADR-022)

**Date:** 2026-12-03
**Project:** LEC Biotec
**Type:** Architecture Decision / Cleanup
**Status:** Completed (PR #81, not yet merged — awaiting user review)

## Summary

Customers can no longer place a priced `standard` order or pay through the
site. The only order-creation path left for a customer is the one LEC-115
(Plan A, PR #80) built: the cart submits straight into the existing
`QuoteRequest` lifecycle, which fulfils into `Order.kind=quote_fulfillment`.
This report covers removing the now-unsanctioned checkout/payment write
surface — the public HTTP routes, the service-layer code and serializers
that backed them once nothing else called them, and the tests that existed
only to exercise that write path — while keeping every read path (historical
orders, payments, admin screens, Order Lookup) untouched.

## Context / Trigger

ADR-021 (quote-request lifecycle, LEC-115's backend) deliberately deferred
"PR4, gate-not-delete": what happens to the priced checkout/Paynow flow once
quote fulfilment exists. The user made that call directly mid-session —
"Remove checkout/payments entirely" — rather than leaving the two paths
coexisting. This report is that PR4, formalised as ADR-022.

## Scope

**Included:** the public routes that create a new `standard` order or a new
payment (`CheckoutValidateView`, the standard-checkout `DeliveryOptionsView`,
`OrderListCreateView`'s `POST`, `PaymentInitiateView`'s route); the
storefront's `/checkout` route, `CheckoutPage`, `PayPanel`, and orphaned
`useCheckout` hooks; the service-layer code and serializers left with zero
remaining callers once those views were gone; the tests that existed only to
exercise the removed HTTP surface.

**Excluded, deliberately:** `apps.payments` in full (models, `mark_paid`,
`reconcile`, the Paynow webhook, `PaymentDetailView`), `Order.kind=standard`
and its data/migrations, `OrderDetailView`/`OrderLookupView`, every admin
order/payment screen. None of this was touched — it's the read path for
history that must keep working for as long as any `standard` order exists.
Deleting `apps/payments` outright or backfilling `OrderStatus` is a separate,
future decision (data-retention), not implied by this one.

## Method

1. Pre-flight production check (operational, not code): queried for any
   `Order(kind=standard, status=pending_payment)` before removing
   `PaymentInitiateView`'s route, since removing it mid-payment would strand
   a real buyer. Found one (`LEC-2026-001008`, a test order placed the same
   day) — got explicit user sign-off ("cancel it") before acting, then
   cancelled it through `orders.services.transition` (the normal lifecycle
   door, over SSH into the production container), not by editing the row
   directly.
2. Removed the views/routes first (`checkout_views.py`, `payments/views.py`,
   their `urls.py` entries), keeping the read-only `GET` paths.
3. **Verified by grep, not assumption, that the service layer behind those
   views had zero remaining callers** before deleting it — this is the
   reusable method here: a view-layer removal doesn't by itself tell you
   whether the service/serializer layer beneath it became dead, so grep for
   every name before deciding to keep "a little dead code" vs. delete it.
   `apps.orders.checkout` (`quote`/`delivery_options`) and
   `services.place_order` had none; deleted outright, along with the four
   serializers that existed solely to describe their I/O.
4. Triaged the three affected test files the same way: `test_checkout.py`
   and `test_checkout_concurrency.py` tested only the now-deleted service
   functions and routes — deleted in full, not rewritten to assert 404,
   since nothing reachable remains to 404 on. `test_payments.py` was read
   test-by-test: six tests that posted to the removed `order-payments` route
   were deleted; every other test (calling `services.initiate`,
   `mark_paid`, the webhook, poll, reconcile directly) was left unchanged,
   since `apps.payments` and its service functions remain real, reachable
   code even with no public route left to reach `initiate` from today.
5. Regenerated `openapi.yaml`/`schema.d.ts` and re-ran both verification
   gates until green.

## Decisions & Findings

- **"Gate the write path, never delete the read path" is the rule, but it
  only protects *data and its read access* — not every function that once
  wrote it.** `place_order`/`checkout.quote`/`delivery_options` and their
  serializers are deleted entirely, because once their views were gone,
  nothing else called them: keeping unreachable code "just in case" is the
  scaffolding CLAUDE.md already rules out, and it's a different thing from
  keeping the `Order`/`Payment` rows and the screens that read them, which
  this change does not touch.
- `services.initiate` (starting a new payment attempt) is kept, unlike
  `place_order`, even though no public route reaches it either — it's part
  of `apps.payments`, which the ADR explicitly keeps in full, and keeping it
  leaves a door open for staff tooling to start a payment on a historical
  order later without rebuilding that logic. This is an asymmetry worth
  naming explicitly rather than leaving implicit: "no caller" alone wasn't
  the only test applied — whether the surrounding app was itself being
  retired or kept mattered too.
- Full `ADR-022` (`docs/decisions/ADR-022-retire-customer-checkout-payments.md`)
  has the complete decision, what's removed vs. kept, and alternatives
  considered (leaving both paths live; deleting `apps/payments` outright;
  a feature flag) and why each was rejected.

## Changes Made

- Backend: `apps/orders/checkout_views.py`, `apps/orders/urls.py`,
  `apps/payments/views.py`, `apps/payments/urls.py` — routes removed.
  `apps/orders/checkout.py` deleted; `apps/orders/services.py`'s
  `place_order` deleted. `apps/orders/serializers.py` and
  `apps/payments/serializers.py` — four and one orphaned serializer
  respectively, deleted.
- Frontend: `/checkout` route, `CheckoutPage.tsx`, `PayPanel.tsx` deleted;
  `App.tsx`, `OrderPage.tsx`, `useCheckout.ts` trimmed of now-orphaned
  references; `packages/api-client/src/site.ts` and `index.ts` — removed
  `startPayment`/`deliveryOptions`/`validateCheckout`/`placeOrder` and their
  types.
- Tests: `apps/orders/tests/test_checkout.py`,
  `apps/orders/tests/test_checkout_concurrency.py` deleted; six
  route-dependent tests removed from `apps/payments/tests/test_payments.py`
  (the rest kept unchanged).
- `docs/state-machines.md` — `Order` row's description updated to note the
  `standard` kind is retired-not-deleted (ADR-022 added to its ADR list).
- `docs/decisions/ADR-022-retire-customer-checkout-payments.md` — new.
- Shipped as PR #81 on `winston/LEC-116-retire-customer-checkout-payments`.

## Verification

- `npm run api:verify`: 1161 passed, 95.68% coverage, ruff/ruff format/mypy
  strict all clean.
- `npm run verify`: 289/289 storefront tests, 11/11 api-client tests, both
  builds, secret scan, content/UI-text gates — all green.
- Manual: production pre-flight check for in-flight `pending_payment`
  orders, with explicit user sign-off before acting on the one found.

## Follow-ups / Deferred

- Deleting `apps/payments` and the `standard` order history outright after
  a future data-retention period — explicitly out of scope, a separate
  decision (noted in ADR-022's "Revisit when").
- PR #81 is open, not yet merged — awaiting the user's explicit in-session
  ask before merge, per the project's process rule.

## References

- `docs/decisions/ADR-021-quote-request-lifecycle.md`,
  `docs/decisions/ADR-022-retire-customer-checkout-payments.md`
- `reports/LEC-2026-12-03-cart-to-quotation-request-plan-a.md` (Plan A,
  shipped first as PR #80)
- `Project_Memory/LEC/MAIN.md`

---

**Completed By:** Claude (Sonnet 5), session continuing from Plan A
**Duration:** ~1 session (test triage, deletion, two full verify gates)
