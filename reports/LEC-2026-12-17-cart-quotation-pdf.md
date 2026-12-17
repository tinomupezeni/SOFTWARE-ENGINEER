# Add Quotation Generation from Cart

**Date:** 2026-12-17
**Project:** LEC Biotec (`lec-biotech-ascend`)
**Type:** Feature implementation
**Status:** Completed (merged to `main` as PR #91 / `8f6beb7`)

## Summary

Implemented a feature letting a signed-in customer generate a downloadable
PDF quotation from their current shopping cart (ProjectFlow task
`d8d26790-bc1c-4b0c-b221-bebb900831ce`), including line items, pricing,
company details, a persistent quotation number, a validity period, and the
site's Terms and Conditions. Delegated to a subagent with full repo context;
result reviewed and logged here.

## Context / Trigger

User asked to check ProjectFlow for new/open work and pick up the LEC
quotation item. Before starting, confirmed via `Project_Memory/LEC/MAIN.md`
that an earlier, unrelated "quotation request" business pivot (ADR-021/022,
a `quote_requests` app replacing priced checkout) had been fully **reverted**
in PR #82 on 2026-12-04 — the live cart is priced again and checkout/Paynow
are active. This task is a document-export feature on top of that priced
cart, not a revival of the reverted no-price lifecycle.

## Scope

**Included:** server-side PDF generation of a quotation document from the
live cart (products, quantities, prices, totals, company letterhead,
quotation number, validity period, T&Cs), a storefront UI entry point to
request/download it, persistence of issued quotations (so a re-download is
stable), tests on both sides.

**Explicitly excluded:**
- Any revival of `apps/quote_requests` (ADR-021/022) — left untouched.
- A bespoke "share" mechanism — a direct file download was judged to satisfy
  "download, print, or share," matching how the codebase already handles
  other generated/downloadable documents (datasheets in `DocumentsPage.tsx`).
- Adding the download action to the cart *drawer* — only `CartPage.tsx` got
  it, since a drawer is for glancing mid-build and the full page is the
  natural place for a review-before-paying document export. Easy to extend
  later.
- Seeding a default value for the new `quotation-validity-days` `SiteSetting`
  into `seed_content.py` — left unseeded (code falls back to a 14-day
  constant) rather than disturbing that file's `BRAND_SETTINGS` force-reset
  semantics without an explicit decision.

## Method

Delegated full implementation to a subagent instructed to read the repo's
own `CLAUDE.md` first and follow its conventions exactly (branch naming,
commit style, verify commands, content gate, no hardcoded storefront copy),
mirror the existing `apps.orders` app's patterns (UUIDv7 PKs,
selectors/services split, Postgres number sequence) for the new
`apps.quotations` app, and leave the branch fully verified but unmerged and
unpushed. Reviewed its final report and spot-checked the branch exists with
the new app present before logging this.

## Decisions & Findings

- **PDF library: `reportlab`** (`>=4,<5`), chosen over `weasyprint` because
  the document is a plain tabular business paper with no CSS layout to
  reproduce; reportlab draws it in pure Python with no new system
  dependencies (Cairo/Pango/GDK-Pixbuf), unlike weasyprint. Justification
  comment added in `apps/api/pyproject.toml` next to the dependency, matching
  that file's existing comment convention.
- **Quotations are immutable per generation**: every `POST` creates a new
  `Quotation` + frozen `QuotationLine` rows priced at that moment (via
  `apps.orders.pricing`/`selectors`), rather than mutating one record — so a
  cart that changes between two downloads produces two distinct quotation
  numbers/documents, consistent with how a real quotation shouldn't silently
  reprice itself.
- **Re-download reprints current letterhead/terms but frozen prices/number**:
  `pdf.py` builds the PDF from the frozen line rows plus the *current*
  company profile and T&Cs text at render time, so a stale quotation still
  shows up-to-date branding/terms without changing what was quoted.
- **Terms and Conditions reused, not duplicated**: pulled from the existing
  published `/p/terms-and-conditions` CMS page's rich-text clauses rather
  than a second authoring surface. If that page is unpublished or empty, the
  terms section is simply omitted (no heading/placeholder), matching the
  content gate's "never render an empty section" rule elsewhere in this
  codebase.
- **No delivery/address step**: `pricing.total()` is called with
  `delivery_minor=0` since this is a cart-level document export, not a full
  checkout quote with a shipping address.

## Changes Made

Branch `winston/LEC-126-cart-quotation-pdf` (local only, not pushed), 2
commits (`4683899`, `3fdd89a`).

Backend — new `apps/api/apps/quotations/` Django app:
- `models.py` (`Quotation`, `QuotationLine`), two migrations (incl. a
  Postgres number sequence, same pattern as `orders_order_number_seq`)
- `selectors.py`, `services.py` (`create_quotation_from_cart`), `pdf.py`
  (`render_quotation_pdf`), `serializers.py`, `views.py`
  (`GenerateQuotationView` — `POST /api/v1/cart/quotation`, idempotency-key
  required; `QuotationPdfView` — `GET /api/v1/quotations/<number>/pdf`), `urls.py`
- Wired into `config/urls.py` and `config/settings/base.py`
- `apps/api/apps/quotations/tests/test_quotations.py` — 14 tests
- `apps/api/pyproject.toml` — added `reportlab` dependency with justification comment

Frontend:
- `packages/api-client/src/site.ts` — `Quotation`/`QuotationLine` types,
  `site.generateQuotation()`
- `packages/api-client/src/schema.d.ts` + `apps/api/openapi.yaml` regenerated
  via `npm run contract`
- `apps/storefront/src/features/cart/useCart.ts` — `useGenerateQuotation()` hook
- `apps/storefront/src/features/cart/CartPage.tsx` — "Download quotation
  (PDF)" button with pending/success/error states
- `apps/api/apps/content/site_text.py` — new `cart.quotation*` keys, exported
  to `apps/storefront/src/test/site-text.json`

## Verification

- `npm run verify`: 298 storefront tests + 11 api-client tests passed; both
  storefront and admin builds succeeded; secret scan, content gate, and
  ui-text gate all PASS. Exit 0.
- `npm run api:verify`: layering gates PASS; `contract:check` clean; ruff
  check/format clean; mypy clean (209 source files); pytest — 1167 passed,
  96.11% coverage (threshold 80%). Exit 0.

## Follow-ups / Deferred

- Pushed, opened as PR #91, and merged to `main` (`8f6beb7`) on the user's
  explicit request. GitHub Actions CI could not run on this PR at all — see
  `DevOps_and_Infrastructure/LEC-2026-12-17-github-actions-billing-blocked-ci.md`
  for that separate finding; merge proceeded on local verify results with
  explicit user approval.
- Decide whether to seed a default `quotation-validity-days` SiteSetting in
  `seed_content.py`, or leave the 14-day code fallback as the permanent
  default.
- Decide whether the download action should also appear in `CartDrawer.tsx`.
- No unrelated bugs were found or fixed during this session — everything
  touched was new code in the new app plus minimal wiring.

## References

- ProjectFlow task: `d8d26790-bc1c-4b0c-b221-bebb900831ce`
- `Project_Memory/LEC/MAIN.md` (updated alongside this report)
- Prior context: `reports/LEC-2026-12-03-retire-customer-checkout-payments-plan-b.md`
  and the ADR-021/022 reversion noted in that project's 2026-12-04 memory entry

---

**Completed By:** Claude (delegated subagent implementation, reviewed and logged by orchestrating session)
**Duration:** ~20 minutes (subagent), single session
