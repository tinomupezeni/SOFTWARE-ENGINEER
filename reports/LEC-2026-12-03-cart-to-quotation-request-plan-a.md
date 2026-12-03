# Cart retires its checkout step, sends straight to ProjectFlow as a quotation request (Plan A of ADR-022)

**Date:** 2026-12-03
**Project:** LEC Biotec
**Type:** Architecture Decision / Feature
**Status:** Completed (Plan A only — Plan B is a separate, deliberately deferred PR)

## Summary
The user confirmed directly that the cart itself is now the quotation —
there is no separate request-a-quote form for what's in it — and that the
priced checkout/payment system is being removed entirely for customers.
This is the "PR4/ADR-022" decision that `docs/decisions/ADR-021-quote-request-lifecycle.md`
explicitly left open. Rather than implement the whole thing in one risky
pass, the work was split into two plans and Plan A shipped: the cart now
submits its lines directly as a `QuoteRequest` (reusing ADR-021's entire
lifecycle, already built and tested), while the priced `/checkout` route
and `apps/payments` are untouched until a pre-flight check confirms no
in-flight payments exist.

## Context / Trigger
Direct user instruction, after a routine wording bug-fix conversation
(LEC-114, see `Frontend_and_UI/LEC-2026-12-03-incomplete-cart-to-quotation-rename.md`):
*"no we are removing checkout there, its now kinda send quotation
request."* Two follow-up questions (asked via `AskUserQuestion`, since this
was a scope jump from a wording fix to retiring a whole payment subsystem)
confirmed: (1) the cart's own lines become the quotation directly, no
separate form, and (2) checkout/payments are being removed entirely, not
kept alongside quote fulfilment.

## Scope
**Included (Plan A, this PR, #80):**
- Extending nothing on the backend's data model — `QuoteRequest`,
  `QuoteRequestItem.sku`, and `Order.kind=quote_fulfillment` already
  existed from ADR-021 (confirmed via exploration to be on `main`, PR #74).
- A new `quote_requests.services.submit_from_cart` + endpoint, converting
  cart lines (always real SKUs) directly into `QuoteRequestItem`s —
  avoiding the free-text `product_ref`-matching path's `ITEM_NOT_RESOLVABLE`
  failure mode entirely for this path.
- Cart drawer/page button swap: "Checkout"/"Proceed to checkout" →
  "Send quotation request," navigating to the existing quote-request
  status page.

**Explicitly excluded from this PR (Plan B, separate, not yet started):**
- Removing the `/checkout` route, `CheckoutPage`, `PayPanel`, or any
  `apps/payments`/`apps/orders` checkout-creation endpoint.
- Writing ADR-022 itself (the formal decision doc) — deferred to open
  with Plan B, since Plan A doesn't retire anything and doesn't need it to
  be additive-safe. Plan B's PR must open with the ADR per CLAUDE.md
  ("architectural decisions get an ADR... as part of the change").
- A pre-flight check of production for any `Order(kind=standard,
  status=pending_payment)` — required before Plan B can safely ship,
  since removing the public payment-initiate route while a customer is
  mid-payment would strand them.

## Method
Used `EnterPlanMode` given the size and irreversibility of "remove
payments" — launched one `Explore` agent first to map the existing
cart→checkout→payment and quote-request architecture before writing a
plan, rather than guessing at what already existed. That exploration
found the entire quote-fulfillment backend (ADR-021) was already merged
and tested on `main`, which changed the plan from "build the no-payment
lifecycle" to "wire the cart into what's already there" — a much smaller
Plan A than it would have looked like without checking first.

## Decisions & Findings
- **The cart lines carry SKUs already** — submitting them as the typed
  form's free-text `product_ref` would have reintroduced exactly the
  `ITEM_NOT_RESOLVABLE` failure the typed form's design exists to guard
  against. `submit_from_cart` sets `sku` directly instead, guaranteeing
  every cart-sourced item resolves at accept time.
- **Sequencing, not a single PR**: Plan A is purely additive (new
  endpoint, new button, old route untouched) and ships with no production
  risk. Plan B is irreversible-ish (removing a route a customer might be
  using right now) and needs an operational pre-flight step with the
  user's sign-off on timing — explicitly not silently bundled into Plan A.
- **Branching gotcha discovered**: this branch was cut from `main`, but
  LEC-114's wording-rename commit (PR #79, still open/unmerged at branch
  time) wasn't in `main` yet. Caught it before shipping stale "Checkout"/
  "View cart" wording a second time, by re-checking `site_text.py` after
  cutting the branch rather than assuming the prior session's fix was
  live. Fixed by cherry-picking `5dbb829` (LEC-114's commit) onto this
  branch before building on top of it — the PR body notes this so a
  reviewer isn't confused by the combined diff.
- **Caught own mistake mid-edit**: an `Edit` call meant to replace the old
  `<Link to="/checkout">` with the new button accidentally deleted the
  adjacent delivery/VAT note paragraph in both `CartDrawer.tsx` and (not
  accidentally this time) correctly preserved it in `CartPage.tsx`. Found
  via a failing test (`findByText(/No payment is taken here/)` — not
  present), not by re-reading the diff — a reminder that running the
  actual tests catches this class of accidental-deletion bug that a
  visual diff read easily misses.

## Changes Made
- `apps/api/apps/quote_requests/services.py` — `submit_from_cart`.
- `apps/api/apps/quote_requests/views.py` — `QuoteRequestFromCartView`.
- `apps/api/apps/quote_requests/urls.py` — `POST /quote-requests/from-cart`.
- `apps/api/apps/quote_requests/tests/test_submit_from_cart.py` — 8 new tests.
- `apps/api/apps/content/site_text.py` — `cart.checkout`/`cart.proceed` →
  "Send quotation request"; `cart.delivery_note`/`cart.delivery_vat_note`
  no longer say "at checkout"; two new keys (`cart.sending_quote`,
  `cart.send_quote_failed`).
- `packages/api-client/src/site.ts` — `submitQuoteRequestFromCart`.
- `apps/storefront/src/features/cart/useCart.ts` — `useSubmitQuoteRequestFromCart`.
- `apps/storefront/src/features/cart/CartDrawer.tsx`,
  `CartPage.tsx` — button swap, navigation to the quote-request status page.
- Generated `openapi.yaml` / `schema.d.ts` regenerated and committed
  (contract:check gate).
- Branch `winston/LEC-115-cart-to-quotation-request`, **PR #80 opened,
  not merged**.

## Verification
`npm run api:verify` (1216/1216, 96.28% coverage) and `npm run verify`
(321 storefront + 11 api-client tests, lint, types, build, secret scan,
content/UI-text gates) both green.

## Follow-ups / Deferred
- Plan B: write ADR-022, remove the public checkout/payment-creation
  routes (`CheckoutValidateView`, `DeliveryOptionsView`'s standard-checkout
  variant, `OrderListCreateView` POST, `PaymentInitiateView`), remove the
  `/checkout` route and `PayPanel` from the storefront — keeping all
  historical `standard`-order and payment data readable (admin screens,
  Order Lookup, Order page) per the user's confirmed answer that the data
  stays even though the write path goes away.
- Pre-flight: query production for any `Order(kind=standard,
  status=pending_payment)` before Plan B deploys; resolve with the user
  how to handle any found (grace window vs. cancel-and-contact) — this is
  an operational decision, not a code change, and must not be silently
  skipped.
- Full plan is recorded at
  `/home/shadowe/.claude/plans/linear-wibbling-turing.md` (local to the
  session that wrote it, not in this repo) — restate the Plan B section
  here or in a new report when that work starts, since the plan file
  itself isn't durable across sessions.

## References
- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-quote-fulfillment-lifecycle-implementation.md`
- `Frontend_and_UI/LEC-2026-12-03-incomplete-cart-to-quotation-rename.md`
  (the wording bug fix immediately preceding this decision)

---

**Completed By:** Claude Code (session with tinomupezeni)
**Duration:** Same session as the user's "remove checkout" instruction
