# Quote-request admin inbox (LEC-111)

**Date:** 2026-12-02
**Project:** LEC Biotec
**Type:** Feature implementation
**Status:** Completed

## Summary

Added the staff-facing half of the ADR-021 quote-request lifecycle: a
"Quote requests" screen in the admin app so staff can see what's been
submitted, follow its history, and withdraw a spam or duplicate request —
without needing ProjectFlow access for that one move. Backend and frontend
both shipped and fully verified in this session.

## Context / Trigger

Earlier the same day, the user approved ADR-021 and asked for the backend
lifecycle to be implemented (`apps.quote_requests`, `Order.kind`). Once that
landed, the user asked "so all is done on the lec stuff" — the answer was
no: there was no way for staff to see a submitted request anywhere, since
the only consumers of the new model were the customer-facing endpoints and
ProjectFlow's internal `mark-quoted` callback. The user's next explicit
instruction was "Start with the admin inbox so staff can see submitted
requests."

## Scope

**In:** list screen (status filter), detail screen (items, history,
withdraw action), the backend endpoints and capabilities they depend on.

**Out, deliberately:** anything that prices a request (that's ProjectFlow's
job, not this screen's), the storefront-side work (quote form, `/quote/
[token]` page, quote-lookup page) — all still open per
`docs/QUOTE_INTEGRATION_PLAN.md` §4.2 and not part of this directive.

## Method

Mirrored the existing Orders admin screens end to end rather than
inventing new conventions: same status-filter-in-URL pattern
(`OrdersScreen.tsx`), same idempotency-key + inline-confirm cancel pattern
(`OrderScreen.tsx`), same `AdminOrderSummarySerializer`/
`AdminOrderSerializer` split (summary for the list, full detail with
history for the single-record screen). Added capabilities rather than
reusing `orders.read`/`orders.write`, since quote requests are a distinct
resource with their own permission surface, even though both currently
resolve to "editor and above."

Ran the full `npm run verify` and `api:verify` gates (not spot checks)
before committing, since this touched `apps/accounts/capabilities.py`
(shared by every admin screen) and regenerated the OpenAPI contract.

## Decisions & Findings

- **Capabilities:** added `quote_requests.read`/`quote_requests.write` to
  `apps/accounts/capabilities.py` rather than gating the new routes behind
  the existing `orders.read`/`orders.write`. A quote request is a distinct
  resource from an order even though ADR-021 wires them together, and a
  future role split (e.g. a ProjectFlow-facing role that shouldn't see
  orders) would otherwise have no capability to turn off independently.
- **Cancellable window:** `services.CANCELLABLE = {submitted, sent_to_pm,
  quoted}` — once a customer has responded (fulfilled/declined) or the
  request has expired, the admin screen shows it read-only. This mirrors
  how `AdminOrderTransitionView` only offers `allowed_next` moves; the
  screen never invites an action the server would refuse.
- **No separate "price this" action in the admin:** deliberately not
  built. Pricing happens in ProjectFlow; building a parallel pricing UI
  here would create two places that can set a price and drift.

## Changes Made

All on branch `winston/LEC-111-quote-request-lifecycle`, commit `b8efd8f`
(local only, not pushed):

- `apps/api/apps/accounts/capabilities.py` — two new capabilities.
- `apps/api/apps/quote_requests/selectors.py` — `staff_quote_requests`,
  `staff_quote_request`.
- `apps/api/apps/quote_requests/services.py` — `CANCELLABLE`,
  `staff_cancel`.
- `apps/api/apps/quote_requests/serializers.py` — four new `Admin*`
  serializers.
- `apps/api/apps/quote_requests/views.py` — `AdminQuoteRequestListView`,
  `AdminQuoteRequestDetailView`, `AdminQuoteRequestCancelView`.
- `apps/api/apps/quote_requests/urls.py`, `apps/api/config/urls.py` — wired
  into `/api/v1/admin/quote-requests/`.
- `apps/api/config/settings/base.py` — `ENUM_NAME_OVERRIDES` entries for
  the two new enums the admin serializers introduced.
- `apps/api/apps/quote_requests/tests/test_admin.py` — 14 new tests.
- `apps/api/openapi.yaml`, `packages/api-client/src/schema.d.ts`,
  `packages/api-client/src/admin.ts`, `packages/api-client/src/index.ts` —
  regenerated contract plus hand-written `quoteRequests`/`quoteRequest`/
  `cancelQuoteRequest` wrapper functions and type aliases.
- `apps/admin/src/features/quote-requests/` (new folder) —
  `QuoteRequestsScreen.tsx`, `QuoteRequestScreen.tsx`, `StatusWord.tsx`,
  `format.ts`, and a `.test.tsx` for each screen (11 new tests).
- `apps/admin/src/App.tsx`, `apps/admin/src/features/layout/commands.ts` —
  routes and sidebar entry.
- `apps/admin/src/features/orders/OrderScreen.tsx`,
  `apps/admin/src/features/orders/format.ts` — unrelated pre-existing gap
  fixed in passing (see Findings in the companion bug-log entry).

## Verification

- `npm run verify` (web gate): lint, types, build, unit tests, secret scan,
  content gate — all PASS. 276/276 storefront tests, 166/166 admin tests
  (11 of them new).
- `npm run api:verify` (API gate): ruff check/format, mypy strict, pytest —
  all PASS. 1176/1176 tests, 96.25% coverage.
- `contract:check`'s expected failure-before-commit (documented house
  behavior, not a defect) was resolved by committing the regenerated
  `openapi.yaml`/`schema.d.ts` alongside the code.

## Follow-ups / Deferred

- Storefront-side work (quote-request form, thank-you page,
  `/quote/[token]` customer page, quote-lookup page) — not started, not
  yet confirmed as the next directive.
- Wiring real `PM_API_BASE_URL`/`PM_API_KEY` once ProjectFlow's own side of
  the integration exists (other developer's track).
- The branch has not been pushed or opened as a PR yet.

## References

- `apps/api/docs/decisions/ADR-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-quote-fulfillment-lifecycle-implementation.md`
- `Frontend_and_UI/LEC-2026-12-02-order-screen-missing-confirmed-status-labels.md`
  (the pre-existing gap fixed in passing, logged separately)

---

**Completed By:** Claude (Sonnet 5), with tinomupezeni
**Duration:** ~1 session
