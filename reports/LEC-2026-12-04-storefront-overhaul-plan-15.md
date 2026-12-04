# LEC Biotec — Storefront & Admin Overhaul (Plan 15, PRs #82–#89)

**Date:** 2026-12-04
**Project:** LEC Biotec (`lec-biotech-ascend`)
**Type:** Product Overhaul / Scope Reversal / Feature Delivery
**Status:** Completed

## Summary
Executed all 8 phases (17 items) of `plan/15-storefront-overhaul-plan.md` across 8 focused, CI-verified PRs (#82–#89), restoring the priced cart/checkout/Paynow flow, overhauling `/products`, `/stem`, `/p/products-we-source`, `/p/services-training`, `/quick-order`, and footer/admin management, and adding Guest account checkout + admin-configured Google Sign-In (`ADR-023`). Deployed `29e9d05` to production (`lecbiotec.com`), synced live CMS pages/settings, verified all live endpoints, and created 11 QA test-case tasks in ProjectFlow assigned to `mutepfamutsa@gmail.com`.

## Context / Trigger
Following a client review of the live site (`https://lecbiotec.com`), the user provided a 17-item overhaul list reversing the quotation-only flow back to priced cart/checkout/Paynow and requesting targeted UX, copy, CMS-manageability, Excel ingestion, and authentication improvements.

## Scope
**Included (17/17 items):**
- **Phase 0 (PR #82, `4e3ecde`):** Revert all 6 quotation-only PRs (#80, #81, #76, #78, #77, #74) back to priced cart/checkout/Paynow, preserving migration continuity via forward migration `orders.0007_remove_order_kind_and_confirmed_status`.
- **Phase 1 (PR #83, `fea2f1f`):** Copy & branding (`"Talk to one of us"`, uppercase `"LEC"`), footer colour matching navbar (`var(--ink)`), slower hero slideshow (`4000ms`/`6000ms`).
- **Phase 2 (PR #84, `c0486ee`):** `/products` `"Some of our products"` subheading, category showcase cards with admin-managed `Category.image` and `"View products"` → `/catalogue?category=<slug>`, `"Browse all our products"` CTA replacing redundant `<ShopGrid />`, and image removal from individual `ProductCard` listings.
- **Phase 3 (PR #85, `e796395`):** `/p/terms-and-conditions` CMS page + legal menu link, structured `BranchesEditor` in Admin → Settings for branches and agents, responsive `auto-fit` footer grid with `Agent` badges.
- **Phase 4 (PR #86, `c2a1fae`):** `/stem` 3 inline horizontal cards (`Construction of Labs`, `Mobile Labs`, `School Science Laboratories`) with admin-managed images and optional links on cards & CTA.
- **Phase 5 (PR #87, `71bff70`):** `/p/products-we-source` (redirecting from `/p/exclusive-products`) with non-exclusive sourcing copy + `product_request_form` (`POST /api/v1/site/product-requests`), plus `/p/services-training` admin-managed `"Training in practice"` photo gallery.
- **Phase 6 (PR #88, `792333b`):** Quick Order `"Upload Excel"` (`.xlsx`/`.xls` via lazy-loaded `read-excel-file/browser` + CSV fallback) and hint-text removal.
- **Phase 7 (PR #89, `29e9d05`):** Guest account (`POST /api/v1/auth/guest`) + Google Sign-In (`POST /api/v1/auth/google`) backed by `ADR-023`, `accounts.0004`, admin-managed `google-client-id` setting, and `AuthPanel` buttons.

**Excluded:**
- Pasting a live Google OAuth Web Client ID into production Admin → Settings (client will add their own Google Cloud credentials directly in Admin → Settings → Auth).

## Method
1. Authored `plan/15-storefront-overhaul-plan.md` with dependency-ordered phases and confirmed 4 key design decisions with the user up front.
2. Shipped one branch/PR per phase, running `npm run verify:all` and full GitHub Actions CI (`API`, `Verify`, `E2E`, `CI success`) and obtaining explicit user approval before each merge.
3. Checked VPS disk space (`df -h`), deployed `main` (`29e9d05`) via `./deploy.sh`, ran `migrate` + `seed_content`, and performed targeted non-destructive CMS updates for existing production rows (`site-name`, `legal` menu, `resources` menu, `/stem` 3 cards, `/p/services-training` gallery).
4. Verified all live production endpoints and logged 11 QA test-case tasks in ProjectFlow.

## Decisions & Findings
- **Migration continuity (Phase 0):** Production Postgres already had `orders.0006_order_kind_and_confirmed_status` applied with `0` `quote_fulfillment` rows; keeping `0006` and adding forward migration `0007_remove_order_kind_and_confirmed_status` ensured zero-downtime migration on deploy.
- **Admin-managed Google OAuth (`ADR-023`):** Storing `google-client-id` as a public `SiteSetting` (group `auth`, env fallback `GOOGLE_CLIENT_ID`) lets admins enable/rotate Google Sign-In without a redeploy while keeping local dev/CI green when unset.
- **Production CMS divergence:** Idempotent `seed_content` intentionally leaves existing pages/menus/settings untouched; post-deploy sync was required to update live `site-name` (`'Lec Biotec'` → `'LEC Biotec'`), add `Terms and Conditions` to `legal`, repoint `exclusive-products` menu item → `products-we-source`, and publish the updated `/stem` and `/p/services-training` sections.

## Changes Made
- PR #82 (`4e3ecde`), PR #83 (`fea2f1f`), PR #84 (`c0486ee`), PR #85 (`e796395`), PR #86 (`c2a1fae`), PR #87 (`71bff70`), PR #88 (`792333b`), PR #89 (`29e9d05`).
- New ADR: `docs/decisions/ADR-023-guest-and-google-auth.md`.
- Plan checklist: `plan/15-storefront-overhaul-plan.md` (17/17 `[x]`).

## Verification
- Every PR (#82–#89) passed 4/4 CI checks (`API`, `Verify`, `E2E`, `CI success`); PR #89 achieved 1151/1151 API tests passing (96.45% total coverage, 100% on new guest/Google auth code).
- Production deploy (`./deploy.sh`): 9/9 containers healthy (`lec_api`, `lec_biotech_ascend`, etc.); `df -h` at 57% (`60G` free).
- Live HTTP checks on `https://lecbiotec.com`:
  - `GET /` → `200`
  - `GET /api/v1/site/settings` → `200`, `site-name='LEC Biotec'`, `google-client-id` present
  - `GET /api/v1/pages/terms-and-conditions` → `200`
  - `GET /api/v1/pages/products-we-source` → `200` (`product_request_form` present)
  - `GET /api/v1/pages/stem` → `200` (`stem_cards=3`)
  - `GET /api/v1/pages/services-training` → `200` (`media_split` gallery present)
  - `GET /api/v1/site/navigation` → `legal` includes `Terms and Conditions`; `resources` includes `Products We Source`.

## Follow-ups / Deferred
- Client/admin to paste their Google Cloud OAuth Web Client ID into **Admin → Settings → Auth (`google-client-id`)** to activate the Google Sign-In button on the storefront.
- QA pass by Mutsa (`mutepfamutsa@gmail.com`) across the 11 ProjectFlow tasks in `LEC Biotec: E-commerce web app`.

## References
- `lec-biotech-ascend/plan/15-storefront-overhaul-plan.md`
- `lec-biotech-ascend/docs/decisions/ADR-023-guest-and-google-auth.md`
- `Project_Memory/LEC/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** 2 sessions (2026-12-03 – 2026-12-04)
