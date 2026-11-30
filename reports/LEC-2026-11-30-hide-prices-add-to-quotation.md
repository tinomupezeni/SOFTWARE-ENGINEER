# Hide prices storefront-wide, rename Add to Cart to Add to Quotation

**Date:** 2026-11-30
**Project:** LEC Biotec
**Type:** Scope Decision / Architecture Decision + Implementation
**Status:** In Progress (PR1 + PR2 complete locally; PR3 + PR4 deferred, need ADR sign-off)

## Summary

Implemented the first two of four phases converting the LEC Biotec storefront
from a priced e-commerce site into a quotation-request platform, per two
ProjectFlow tasks (`041a028b` "Remove Product Prices from the Website",
`ef930e84` "Replace Add to Cart with Add to Quotation"). PR1 strips all
customer-facing price/total display and replaces it with the existing banded
stock signal; PR2 renames "Add to Cart" to "Add to Quotation" via site_text
defaults. Both are committed locally on their own branches, fully verified,
not pushed or merged. PR3 (a new no-payment `QuoteRequest` lifecycle) and PR4
(disposition of `apps/payments`/VAT machinery) are scoped but deliberately not
started — they require ADR-021 and ADR-022 to be drafted and accepted first,
since they touch the ADR-020-governed order lifecycle and real payment code.

## Context / Trigger

User asked to hide price on the storefront catalogue card per a client
mockup, and pointed at ProjectFlow for an assigned task on this. ProjectFlow
turned up two related tasks. Exploration showed the storefront's cart/
checkout is wired directly into a priced, VAT-calculating, Paynow-integrated
order lifecycle (ADR-013/014/020) — a literal "strip the price text" change
would leave a checkout that still prices, taxes, and charges internally while
showing the customer no numbers. This was scoped as a 4-PR program rather
than one change.

## Scope

**Included (this session):**
- PR1: hide price/totals everywhere customer-facing (catalogue cards, product
  page, cart, checkout review, order history, quick order); public catalogue
  serializers stop emitting price fields.
- PR2: rename "Add to Cart" → "Add to Quotation" via `site_text.py` defaults.

**Explicitly excluded (deferred, not overlooked):**
- PR3 (new `QuoteRequest`/no-payment lifecycle) and PR4 (payments/pricing
  disposition) — both need an ADR drafted and accepted by the user first, per
  this repo's own ADR-020 precedent and the project's "architectural
  decisions get an ADR, written as part of the change" rule. Starting
  lifecycle/payment-retirement code without that sign-off risks the same
  class of bug ADR-020 was written to prevent (implicit state machines).
- `PayPanel.tsx`'s price display was deliberately left alone within PR1 — the
  actual payment step is the one place a figure is being transacted, not
  browsed, and removing it there is PR3/PR4's job once the lifecycle actually
  stops requiring payment.

## Method

1. Checked ProjectFlow (`list_my_tasks`) for assigned work before writing any
   code, per the user's explicit ask.
2. Two parallel Explore agents mapped (a) every price-display and cart/
   checkout UI surface, and (b) the backend order/payment/inventory lifecycle
   structure, endpoints, and ADR-020 state tables.
3. One Plan agent synthesized both maps into a 4-PR program plan, respecting
   CLAUDE.md's migration/layering/idempotency/ADR rules.
4. Entered plan mode, asked the user to scope the session (chose "PR1 + PR2
   now, PR3/PR4 deferred"), wrote the approved plan, exited plan mode.
5. Delegated PR1 and PR2 to two separate implementation agents, each in an
   isolated git worktree on its own branch, each following strict TDD
   (failing test before implementation) and running the full verify gate
   (`npm run verify`, `npm run api:verify`, e2e) before reporting done.

## Decisions & Findings

- **Reuse, don't duplicate, the stock signal.** The backend already had a
  banded stock contract (`LOW_STOCK_THRESHOLD = 10`, "in_stock"/"low"/
  "backorder"/"out") and a `StockPill` frontend component implementing "Only
  {count} left" — CLAUDE.md's "Public stock is banded, never exact above ten
  units" rule. PR1 extracted the banding logic into a shared `band_stock()`
  helper and wired it everywhere price used to render, rather than inventing
  a parallel mechanism.
- **Gate the public/admin serializer split via context, not duplication.**
  Admin's product editor (LEC-066) still needs to read/write price. PR1 added
  a `context={"public": True}` flag to the existing catalogue serializers
  (`get_fields()` override) rather than forking a second serializer class —
  avoids drift between two near-identical serializers.
- **Four-PR split, not one giant change.** Per "one directive per branch,"
  the program was split so PR1/PR2 (reversible, UI/copy-only) could ship
  independently of PR3/PR4 (new lifecycle, payment-system disposition), which
  need their own ADRs first. This also meant PR1 intentionally leaves a
  short-lived awkward state (checkout still prices/charges internally, just
  doesn't show the numbers) — flagged explicitly rather than hidden, with the
  expectation PR3 follows soon to remove the underlying payment step too.
- **Dead code removed, not just hidden.** `useAcceptPrices` hook and subtotal
  computation in `useCart.ts`/`cartStore.ts` were deleted rather than left
  unreferenced, per the repo's general anti-scaffolding stance.
- **site_text keys edited, not renamed.** Per ADR-017, `cart.add`/`cart.adding`
  /`cart.add_named`'s default strings changed; the key names themselves (and
  the `/cart` route) stayed the same, since URLs and key identifiers aren't
  customer-facing prose and renaming them would be a wider, riskier refactor
  than the task asked for.

## Changes Made

**Branch `winston/LEC-106-hide-prices-show-stock`** (committed locally, not
pushed):
- Backend: `apps/api/apps/catalogue/serializers.py` (public/admin field
  gating + shared `band_stock()`), `apps/api/apps/catalogue/views.py` (public
  views pass `context={"public": True}`), `apps/api/apps/orders/serializers.py`
  (`CartLineSerializer` gains `stock`), `apps/api/apps/content/site_text.py`
  (removed dead price/VAT-total keys), regenerated `apps/api/openapi.yaml` +
  `packages/api-client/src/schema.d.ts`.
- Frontend: `ProductCard.tsx`, `ProductPage.tsx`, `PackSizeRail.tsx`,
  `cart/CartLines.tsx`, `cart/CartDrawer.tsx`, `cart/CartPage.tsx`,
  `cart/useCart.ts`, `checkout/CheckoutPage.tsx`, `checkout/OrderPage.tsx`,
  `account/AccountPage.tsx`, `quick-order/QuickOrderPage.tsx`.
- Tests: new/updated backend (`test_shop_cards.py`, `test_search.py`,
  `test_quick_order.py`, `test_cart.py`) and frontend (`shop-card.test.tsx`,
  `catalogue.test.tsx`, `shop-grid.test.tsx`, `product-grid.test.tsx`,
  `cart.test.tsx`, `cart-page.test.tsx`, `checkout.test.tsx`,
  `quick-order.test.tsx`) plus e2e spec updates (`cart.spec.ts`,
  `catalogue.spec.ts`).

**Branch `winston/LEC-107-add-to-quotation-wording`** (committed locally, not
pushed, commit `0ea216c`):
- `apps/api/apps/content/site_text.py`: `cart.add`/`cart.adding`/
  `cart.add_named` default strings reworded to "quotation" framing.
- `apps/storefront/src/test/site-text.json` (regenerated export fixture),
  `apps/storefront/src/features/cart/cart.test.tsx` (3 assertions updated).

## Verification

Both branches independently ran the full local gate before being reported
done:
- **LEC-106:** `npm run verify` PASS, `npm run api:verify` PASS (1114/1114
  backend tests, 96.28% coverage), `npm run test:e2e` (storefront) PASS. 0
  type errors, lint clean, secret/content/ui-text gates clean.
- **LEC-107:** `npm run verify` PASS, `npm run api:verify` PASS (1112/1112
  backend tests, 96.27% coverage). 0 type errors, lint clean, secret scan
  clean, no OpenAPI/schema drift.

Both worktrees needed a local-only fix to run at all (not a product bug):
`apps/api/.env` was missing (copied from `.env.example`, gitignored, not
committed), and one worktree additionally needed its own `node_modules`
installed rather than resolving the main checkout's stale symlinked
`@lec/api-client` schema.

## Follow-ups / Deferred

- **ADR-021** (quote-request lifecycle: states, ALLOWED table, `Order.kind`
  discriminant vs. new model, whether a request reserves stock) must be
  drafted and accepted before PR3 starts.
- **ADR-022** (disposition of `apps/payments`/`pricing.py`/`checkout.py` for
  the customer path — current recommendation: gate, don't delete) must be
  drafted and accepted before PR4 starts.
- Neither branch has been pushed or had a PR opened; that's the user's call,
  not done automatically per this session's instructions.
- `docs/state-machines.md` needs a new `QuoteRequest` row once PR3 lands
  (ADR-020's own rule).

## References

- Plan file: `/home/shadowe/.claude/plans/reflective-watching-valley.md`
- ProjectFlow tasks: `041a028b-ac9a-4009-bfa5-dfef6d7523cf`,
  `ef930e84-67ce-4eb7-82c0-326299d4d546`
- Repo ADRs referenced: ADR-013 (Paynow), ADR-014 (order lifecycle), ADR-017
  (site text), ADR-020 (every lifecycle is a declared table with one door)

---

**Completed By:** Claude (agent session), on behalf of tinomupezeni
**Duration:** ~1 session (exploration + planning + two parallel implementation
agents)
