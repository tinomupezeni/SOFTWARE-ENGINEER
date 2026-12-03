# Quote Request Lookup Page (LEC-113)

**Date:** 2026-12-03
**Project:** LEC Biotec
**Type:** Feature (closing a deferred item from an existing program)
**Status:** Completed

## Summary
Built the "lost-the-link" quote-request lookup page: a customer can find their
ProjectFlow-sourced quote request by its reference (`pm_reference`) and the
email it was requested under, with no account needed. This was the one item
left open in `docs/QUOTE_INTEGRATION_PLAN.md` §4.2 after the ADR-021
no-payment quote-fulfilment lifecycle (LEC-111, PR #74) shipped on
2026-12-02. Shipped on branch `winston/LEC-113-quote-request-lookup`, PR #76
(pushed, not merged — awaiting review per the self-merge process rule).

## Context / Trigger
The user asked to "adopt the direction" of a generic, externally-shared
Claude artifact ("LEC Quote Integration" — a self-contained Django scaffold
for a website⇄PM quote flow) and to cross-reference ProjectFlow's own task
list for this project. Investigation found the artifact's direction was
already superseded: `Project_Memory/LEC/MAIN.md` and ProjectFlow's task
board showed the real integration (ADR-021, `apps/quote_requests`,
`pm_client.py`) was already designed and merged to `main`, built to fit
ProjectFlow's actual architecture rather than the artifact's generic
multi-tenant assumptions. The user was asked which open thread to pick up
next and chose the quote-lookup page.

## Scope
**Included:** the LEC-website side of the lookup — backend endpoint,
selector, serializer, URL, throttle scope, site-text keys, and the
storefront page plus its entry points.

**Excluded:**
- ProjectFlow's own side of the integration (intake endpoint, outbound
  webhooks) — a separate developer's track, out of scope for this repo.
- Verifying whether PR1/PR2 (hide prices, "Add to Quotation" wording) are
  merged — ProjectFlow still shows those tasks IN_PROGRESS; the user chose
  the lookup page over investigating that discrepancy this session.
- The outbound webhook receiver (Phase 2 of the integration plan) —
  explicitly deferred in the plan itself, not part of Phase 1's core loop.

## Method
Read the existing `OrderLookupView`/`order_for_lookup`/`OrderLookupSerializer`
trio (`apps/orders`) as the template — the project already has this exact
pattern (POST-not-GET so the email never lands in a URL or log, identical
404 for every kind of miss) for orders, so the quote-request version mirrors
it field-for-field rather than inventing a new shape.

## Decisions & Findings
- **Lookup key is `pm_reference`, not `id`.** The only customer-facing,
  memorable identifier on a `QuoteRequest` is ProjectFlow's own reference
  (e.g. "QR-2026-000123"), set once `send_to_pm` succeeds. `id` is a UUID
  never shown to the customer as a thing to retype. A blank `pm_reference`
  (request never reached ProjectFlow) can never match a lookup, by
  filtering it out of the query rather than special-casing it in the view.
- **Reused `QuoteRequestSerializer` for the response** rather than writing a
  restricted "tracking" shape the way `OrderTrackingSerializer` exists for
  orders. Unlike `Order`, `QuoteRequest` already carries no address, phone
  or customer email in its serializer — the fields that make
  `OrderTrackingSerializer` necessary simply aren't on this model. Reusing
  it also keeps the frontend's existing status-rendering logic directly
  reusable once signed in.
- **No accept/decline inline on the lookup page.** A found-but-signed-out
  visitor is shown the status and told to sign in, not given an
  accept/decline form built from the lookup response. Responding already
  requires an account (ADR-021, same rule as the cart); duplicating that
  logic on an unauthenticated page would mean re-deriving the same
  address/delivery/accept flow twice, once per auth state.

## Changes Made
- `apps/api/apps/quote_requests/selectors.py` — `quote_request_for_lookup`
- `apps/api/apps/quote_requests/serializers.py` — `QuoteRequestLookupSerializer`
- `apps/api/apps/quote_requests/views.py` — `QuoteRequestLookupView`
  (`AllowAny`, `ScopedThrottle`, scope `quote_request_lookup`, `10/min`)
- `apps/api/apps/quote_requests/urls.py` — `POST /quote-requests/lookup`
- `apps/api/config/settings/base.py` — new throttle rate
- `apps/api/apps/content/site_text.py` — `quote.lookup_*` keys (9 new),
  exported via `manage.py export_site_text`
- `packages/api-client/src/site.ts` — `site.lookupQuoteRequest`
- `apps/storefront/src/features/quote-requests/QuoteRequestLookupPage.tsx`
  (new) — mirrors `OrderLookupPage`'s visual language
- `apps/storefront/src/App.tsx` — route `/request-a-quote/lookup`, ahead of
  the `:id` route (same ordering reason as `/orders/lookup`)
- Entry points added: `QuoteRequestPage`'s header, `QuoteRequestStatusPage`'s
  not-found state
- `apps/api/openapi.yaml` + `packages/api-client/src/schema.d.ts` —
  regenerated via `npm run contract`
- Tests: 5 new backend (`TestLookup` in `test_lifecycle.py`), 3 new
  frontend (`quote-requests.test.tsx`)

## Verification
- `npm run api:verify`: 1206/1206 passed, 96.28% coverage
- `npm run verify`: storefront/admin builds, lint, content-gate and
  ui-text-gate all green
- `npm run contract`: regenerated and committed (would otherwise fail
  `contract:check`'s `git diff --exit-code`)

## Follow-ups / Deferred
- ProjectFlow's own side of the integration (intake endpoint, outbound
  webhooks) — other developer's track.
- Whether "Replace Add to Cart with Add to Quotation" (ProjectFlow task
  `ef930e84`) and "Remove Product Prices" (`041a028b`) are actually merged —
  both still show IN_PROGRESS on ProjectFlow despite memory notes saying
  PR1/PR2 were done locally on 2026-11-30; worth checking next session.
- `facfffbe` ("Route Quotation Requests into Project Flow") and `1fa0882a`
  ("Redirect Quotation Requests to a Request Form or WhatsApp") remain TODO
  on ProjectFlow's board — likely tracking the other developer's side and/or
  the already-shipped `/request-a-quote` form, but not confirmed either way.

## References
- `docs/QUOTE_INTEGRATION_PLAN.md` (this repo)
- `docs/decisions/ADR-021-quote-request-lifecycle.md` (this repo)
- `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-quote-fulfillment-lifecycle-implementation.md`
- `reports/LEC-2026-12-02-storefront-request-a-quote-form.md`
- `reports/LEC-2026-12-02-storefront-quote-accept-decline.md`
- PR #76: https://github.com/winstonjthinker/lec-biotech-ascend/pull/76

---

**Completed By:** Claude (Sonnet 5), with tinomupezeni
**Duration:** One session
