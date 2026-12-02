# Storefront quote-request accept/decline flow

**Date:** 2026-12-02
**Project:** LEC Biotec (lec-biotech-ascend)
**Type:** Feature build (third piece of LEC-111)
**Status:** Completed

## Summary
Built the customer-facing accept/decline step of the LEC-111 quote-request
lifecycle: once ProjectFlow prices a submitted request, the buyer returns to
the existing storefront status page and either accepts (choosing which
priced items, in what quantity, to which address and delivery option) or
declines (with an optional reason). Accepting creates a `quote_fulfillment`
order directly — no cart, no payment. Shipped as commit `8a570e2` on
`winston/LEC-111-quote-request-lifecycle`.

## Context / Trigger
This is the third and last storefront-side piece of LEC-111 (ADR-021),
following the staff admin inbox and the submission form built earlier in
this session's work on this branch. Each piece was started only after an
explicit user instruction ("Now build the storefront quote-request form",
then "keep going" once the form shipped).

## Scope
In: the accept/decline UI on `/request-a-quote/:id`, a new unpriced
delivery-options endpoint to support it, and the hooks/types/tests that
wire it to the existing `POST /quote-requests/{id}/respond` endpoint (built
in an earlier piece of this same lifecycle work).

Out: anything on the ProjectFlow side (another developer's scope per the
user's own split at the start of this initiative); a quote-lookup-by-email
page for a lost link (identified in `docs/QUOTE_INTEGRATION_PLAN.md` §4.2
as a remaining item, not started without explicit instruction).

## Method
Reused existing UI and data patterns rather than inventing new ones:
checkout's `useAddresses`/`AddressForm` and its address/delivery
radio-list JSX were adapted directly, consistent with the project's
existing precedent that `OrderPage` already lives in the checkout feature
folder and the codebase does not enforce feature isolation. TDD throughout:
backend endpoint + 4 tests written and green before any frontend work, then
the frontend hooks/page, then the storefront test suite extended to cover
the new behavior, confirmed green before running the full verify gates.

## Decisions & Findings
- **A new, narrower delivery-options endpoint, not a reuse of checkout's.**
  Checkout's `GET .../delivery-options` requires and prices against a
  non-empty cart; quote acceptance has no cart at all, and delivery on a
  `quote_fulfillment` order is always free (`delivery_minor` is hard-set to
  0 by `create_quote_fulfillment_order`). Modifying the existing endpoint's
  contract to accommodate an unrelated, unpriced caller would have made it
  harder to reason about for its real (cart-priced) use. Added
  `GET /api/v1/quote-requests/delivery-options?address_id=` instead,
  backed by the same `orders_selectors.delivery_methods_for` the priced
  endpoint already uses, just serialized without a price field.
- **Accept/decline lives on the existing `/request-a-quote/:id` page, not a
  separate `/quote/[token]` route.** The original integration spec used
  generic "token in URL" language, but the real backend contract
  (`POST /quote-requests/{id}/respond`) is `IsAuthenticated` plus a UUID
  path param — there is no bearer token to put in a URL. Extending the
  session-authenticated status page the buyer already lands on (from the
  confirmation email or right after submitting) keeps the implementation
  honest to what the backend actually does.
- **Partial acceptance is first-class.** Each priced item is its own
  checkbox + quantity field, defaulted to checked/full quantity; an
  unchecked item is simply excluded from `selected`, and a typed quantity
  is clamped to `[1, quoted quantity]` client-side before submit. This
  lets a buyer take what is in stock now and leave the rest for a future
  request, rather than all-or-nothing.
- **`QuoteRequestAcceptResult` is a hand-typed interface, not generated
  from the OpenAPI schema.** The backend's `@extend_schema` on the respond
  view documents only the decline-shaped response (a pre-existing
  simplification, noted in that view's own code comment — the real branch
  is read from `action` at runtime). The actual accept response is
  `{quote_request, order}`. This is a known, pre-existing contract-doc gap
  in the backend from an earlier piece of this lifecycle work; not
  addressed here since it was out of this piece's scope, but worth a
  future fix if the respond endpoint is touched again.

## Changes Made
- `apps/api/apps/quote_requests/serializers.py` — `QuoteRequestDeliveryOptionSerializer`.
- `apps/api/apps/quote_requests/views.py` — `QuoteRequestDeliveryOptionsView`.
- `apps/api/apps/quote_requests/urls.py` — `quote-requests/delivery-options` route.
- `apps/api/apps/quote_requests/tests/test_lifecycle.py` — `TestDeliveryOptions` (4 tests).
- `apps/api/apps/content/site_text.py` — 23 new `quote.*` accept/decline copy keys.
- `apps/api/openapi.yaml`, `packages/api-client/src/schema.d.ts` — regenerated.
- `packages/api-client/src/site.ts`, `index.ts` — new types + wrapper functions
  (`quoteRequestDeliveryOptions`, `acceptQuoteRequest`, `declineQuoteRequest`).
- `apps/storefront/src/features/quote-requests/useQuoteRequests.ts` —
  `useQuoteRequestDeliveryOptions`, `useAcceptQuoteRequest`, `useDeclineQuoteRequest`.
- `apps/storefront/src/features/quote-requests/QuoteRequestStatusPage.tsx` —
  rewritten to add `AcceptDeclinePanel`, `AcceptItemRow`, `NameField`, `TextField`.
- `apps/storefront/src/features/quote-requests/quote-requests.test.tsx` —
  11 new tests covering accept (full/partial quantity, unchecked-item
  exclusion, server refusal, no-delivery-option case, new-address case) and
  decline (with/without reason, server refusal), plus fulfilled/declined
  terminal-state rendering.

## Verification
```
VERIFICATION REPORT
==================
Build:     PASS
Types:     PASS (0 errors)
Lint:      PASS
Tests:     PASS (storefront quote-requests 20/20; backend 1180/1180, 96.26% coverage)
Security:  PASS
Diff:      AUDITED
```
Full `npm run verify` web gate and backend `ruff check`, `ruff format --check`,
`mypy apps/quote_requests`, `pytest -q` all run clean. Committed as `8a570e2`.

## Follow-ups / Deferred
- Quote-lookup-by-email page (mirroring `OrderLookupPage`), for a buyer who
  lost the confirmation email — explicitly deferred per
  `docs/QUOTE_INTEGRATION_PLAN.md` §4.2, pending the user's next instruction.
- The respond endpoint's `@extend_schema` response documents only the
  decline shape; the accept shape (`{quote_request, order}`) is undocumented
  in the generated OpenAPI contract. Worth fixing the next time that view
  is touched, rather than as a standalone change.

## References
- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `docs/QUOTE_INTEGRATION_PLAN.md`
- Earlier pieces of this same initiative: commits `a4a607c`, `b8efd8f`, `7ca572e`
- `Project_Memory/LEC/MAIN.md`

---

**Completed By:** Claude (Sonnet 5), with tinomupezeni
**Duration:** Single session (continuation of the LEC-111 branch work)
