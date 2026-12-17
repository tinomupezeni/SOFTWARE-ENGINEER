# LEC Biotec — Memory Index

**Last updated:** 2026-12-17 (cart-to-PDF quotation feature merged to `main`
as PR #91 / `8f6beb7` and **deployed to production**; GitHub Actions CI
found blocked org-wide by a billing failure, merged past it on explicit
user approval using local verify results)
**Project repo:** `/home/shadowe/Projects/lec-biotech-ascend` (GitHub:
`winstonjthinker/lec-biotech-ascend`)
**One-line what-it-is:** A laboratory-supply e-commerce platform for LEC
Biotec (Zimbabwe/South Africa/Zambia): a storefront + CMS-backed admin
being rebuilt from a static brochure site into a transacting platform.

Read this file first, every session, before touching the codebase. The
project's own `CLAUDE.md` (repo root) is the authoritative, detailed
architecture/process reference — read it too; this file is a thinner
orientation layer plus the "why" and "non-obvious" notes that don't belong
there.

## What this project is

npm-workspaces monorepo: `apps/storefront` (Vite+React 18 customer site),
`apps/admin` (Vite+React 18 admin at `/admin`), `apps/api` (Django 5 +
DRF), `packages/ui` (shared primitives/design tokens),
`packages/tsconfig`. Non-standard things worth knowing up front: the
storefront renders *everything* from the database via a CMS section
registry (no hardcoded marketing copy/images — enforced by a content
gate), and the admin's palette is literally what's served to visitors
(design tokens live in `@lec/ui`, shared by both apps).

## Current state

- **Production:** deployed 2026-12-04 (`29e9d05` on `main`, completing all 8 phases / 17 items of `plan/15-storefront-overhaul-plan.md` across PRs #82–#89). Priced cart, checkout, and Paynow are **active again** (all 6 quotation-only PRs #74/#76/#77/#78/#80/#81 were reverted in PR #82 with forward migration `orders.0007_remove_order_kind_and_confirmed_status`). Key shipped capabilities:
  - `/products`: category showcase with `"Some of our products"` subheading, admin-managed category images, `"View products"` → `/catalogue?category=<slug>`, `"Browse all our products"` → `/catalogue`; individual `ProductCard` images removed on `/catalogue` (PR #84).
  - Branding & layout: `"Talk to one of us"`, uppercase `"LEC"`, footer ground matches navbar (`var(--ink)`), slower hero slideshow (`4000ms`/`6000ms`) (PR #83).
  - Footer & Admin: `/p/terms-and-conditions` CMS page + legal menu link, structured `BranchesEditor` for branches & agents in Admin → Settings, responsive `auto-fit` footer grid (PR #85).
  - `/stem`: 3 inline horizontal cards (`Construction of Labs`, `Mobile Labs`, `School Science Laboratories`) with admin-managed images and optional links on cards & CTA (PR #86).
  - `/p/products-we-source` (redirecting from `/p/exclusive-products`) with interactive `product_request_form` (`POST /api/v1/site/product-requests`), plus `/p/services-training` admin-managed `"Training in practice"` photo gallery (PR #87).
  - `/quick-order`: `"Upload Excel"` (`.xlsx`/`.xls` via lazy-loaded `read-excel-file/browser` + CSV fallback) with hint text removed (PR #88).
  - Client auth (ADR-023, PR #89): `POST /api/v1/auth/guest` (1-click session-backed guest customer account) and `POST /api/v1/auth/google` (Google Identity Services ID token verification driven by admin-managed `SiteSetting` `google-client-id` in Admin → Settings → Auth).
  - All 9 containers healthy (`lec_api`, `lec_biotech_ascend`, `lec_worker`, `lec_beat`, `lec_postgres`, `lec_redis`), live endpoints verified on `https://lecbiotec.com`, disk on `chemglee-vps` 57% used (`60G` free on `/`). See `reports/LEC-2026-12-04-storefront-overhaul-plan-15.md`. **Reminder:** `chemglee-vps` disk is shared across projects and has no retention policy on `/home/administrator/backups/` — always check `df -h` before deploying (`DevOps_and_Infrastructure/LEC-2026-12-03-vps-disk-full-unrotated-hbec-backups.md`).
  - `chemglee-vps` (SSH alias `chemglee-vps`), containers `lec_api`, `lec_worker`, `lec_beat`, `lec_postgres`, `lec_redis`, `lec_biotech_ascend` (storefront+admin bundle, served at `127.0.0.1:8083`, reverse-proxied to `lecbiotec.com`). Deploy via `./deploy.sh` from a local checkout (Docker context `vps-tino`, remote `administrator@93.127.143.153`, app dir `/opt/webapps/lec-biotech`; requires a local `.env`).
  - 11 QA test-case tasks covering all 17 items created in ProjectFlow (`LEC Biotec: E-commerce web app`) and assigned to Mutsa (`mutepfamutsa@gmail.com`).
- **In progress:** Catalogue CSV import had a reported "can't import"
  issue (2026-11-24) — root cause and fix are in
  `Backend_and_API/LEC-2026-11-24-catalogue-import-apply-race-false-400.md`.
  The underlying plan/apply TOCTOU (catalogue state can change between
  "Check the file" and "Apply") is accepted behavior, not eliminated —
  watch for recurrence reports and don't assume this class of import
  failure is a new bug without checking that log first.
- Most ProjectFlow tasks for this project are DONE; open items as of
  2026-11-24: "Evaluate VR Headset Options" (low), "Research and Quote
  Google Ads Campaign" (high) — neither is codebase work.
- 2026-11-26: fixed the storefront catalogue filter sidebar
  (`FacetPanel.tsx` / `CataloguePage.tsx`) overflowing long category labels
  into the product grid — a flex child missing `min-w-0` defeated an
  otherwise-correct `truncate`. See
  `Frontend_and_UI/LEC-2026-11-26-facet-panel-label-overflow.md`. Also
  fixed a content-gate false failure from hex literals left in `Navbar.tsx`
  comments — see
  `Frontend_and_UI/LEC-2026-11-26-navbar-comment-hardcoded-hex.md`. Note
  for future reports: the user described this as "on the admin side," but
  the actual component is `apps/storefront`; `apps/admin`'s catalogue
  filters are plain `<select>` dropdowns with no radio-button UI at all.
- 2026-11-26 (later): fixed the home hero's `show_carousel` slideshow
  toggle, which did nothing in production — the live hero's `style.ground`
  is `"paper"` (not the seed default `"ink"`), so it renders through
  `LightHero`, which never had rotation logic at all (it only ever picked
  one static image). Extracted the rotation into a shared
  `useSlideRotation` hook used by both `LightHero` and `InkHero`'s
  `BackgroundCarousel`. See
  `Frontend_and_UI/LEC-2026-11-26-paper-hero-slideshow-never-rotated.md`.
  **Important for future sessions:** always check the *live* published
  page's `style.ground` via `GET /api/v1/pages/home` before assuming
  `seed_content.py`'s defaults reflect production — the admin can and does
  diverge from the seed.
- Also merged and deployed PR #67 (LEC-093, ADR-020 explicit state
  machines) and PR #68 (LEC-097, ink hero visibility fix) this session,
  plus added the real Google Search Console verification file/meta tag.
- 2026-11-26 (later still): added product search to the admin catalogue
  screen (LEC-099) — `GET /api/v1/admin/products` gained `q` and `brand`
  params. Deliberately reused `apps/catalogue/search.py` (the storefront's
  ranked search: exact catalogue number first) rather than writing a
  second search implementation, passed `selectors.products(include_unpublished=True)`
  so drafts are searchable — never by pointing the admin at
  `PublicProductSearchView`, which explicitly refuses `include_unpublished`.
  A non-empty `q` is capped, not cursor-paginated (ranked order can't be
  keyset-paginated), same trade-off as the public endpoint. Admin UI: a
  debounced search box + brand filter, search term in the URL via
  `useSearchParams` (`OrdersScreen.tsx`'s existing convention).

- 2026-11-30: Business direction change in progress — LEC Biotec is moving
  from a priced storefront to a quotation-request model (client no longer
  wants prices shown; buyers submit quote requests instead of placing paid
  orders). Scoped as a 4-PR program (see
  `reports/LEC-2026-11-30-hide-prices-add-to-quotation.md`). **Done locally,
  not pushed/merged:** PR1 `winston/LEC-106-hide-prices-show-stock` (strips
  price/totals from every customer-facing surface, reuses the existing
  banded `StockPill`/`stock` contract everywhere a price used to show) and
  PR2 `winston/LEC-107-add-to-quotation-wording` (site_text.py default-string
  rename, "Add to cart" → "Add to Quotation"). Both fully verified
  (`npm run verify` + `api:verify` green, 96%+ coverage) on separate branches
  in separate worktrees. **Not started, blocked on ADR sign-off:** PR3 (a new
  no-payment `QuoteRequest` lifecycle replacing the priced checkout for
  customers — needs ADR-021) and PR4 (disposition of `apps/payments`/
  `pricing.py`/`checkout.py` for the customer path, recommendation is
  gate-not-delete — needs ADR-022). **Important for future sessions:**
  `apps/payments` (Paynow) and the VAT/pricing machinery in `apps/orders`
  are still fully wired and load-bearing as of this note — checkout still
  prices and can still charge internally, PR1 only stopped *displaying* the
  numbers. Don't assume payments are gone or optional until PR3/PR4 land.
  ProjectFlow tasks tracking this: `041a028b` (prices) and `ef930e84`
  (Add to Quotation wording).

- 2026-12-02: Added a slide-in/slide-out scroll reveal to the catalogue grid
  (`ProductCard`), the catalogue/sector landing header (`CatalogueLanding`),
  and cart line items (`CartLines`' `LineRow`) — LEC-109, PR #72 (open, not
  merged). `useReveal` moved from `apps/storefront/src/features/marketing/`
  to `apps/storefront/src/hooks/useReveal.ts` so non-marketing features
  don't reach into the marketing folder; every existing marketing caller
  (ProductsShowcase, HeroSection, SectorsSection, StemSection, TrustBar,
  CtaSection, IntroSection, TestimonialsSection, DifferentiatorsSection,
  `useSlideRotation`, `Footer`) was repointed to the new path with no
  behavior change — they still default to `once: true` (reveal once, stay
  revealed). The new catalogue/cart surfaces use `once: false`, so they
  genuinely slide back out once scrolled past, via a plain Tailwind class
  toggle (`revealClass` in `useReveal.ts`) rather than framer-motion, to
  keep per-card cost near zero on a long grid. See
  `reports/LEC-2026-12-02-scroll-reveal-hook-relocation.md` for the full
  write-up. **Important for future sessions:** `useReveal` now lives in
  `src/hooks/`, not `features/marketing/` — don't recreate a second copy in
  marketing if you forget this.

- 2026-12-02 (separate session, same day): Added a `customer_reviews` CMS
  section type — **LEC-110** (LEC-109 was already in use by the scroll-reveal
  work above when this session started; next free number used instead),
  branch `winston/LEC-110-customer-reviews-section`. Reviewer cards (name,
  1-5 integer star rating, comment, optional role), following the
  `testimonials` section's exact registration pattern in
  `apps/api/apps/content/sections.py` (serializer + `Field` descriptors +
  `starter`, zero bespoke admin code — the rating field becomes a `number`
  input purely because `_editor_type` already maps `IntegerField` →
  `"number"`). Frontend:
  `apps/storefront/src/features/content/sections/CustomerReviewsSection.tsx`,
  wired into `SectionRenderer.tsx`'s type map; responsive card grid
  (`sm:grid-cols-2 lg:grid-cols-3`) using `cardGlass`/`groundClass` tokens,
  decorative SVG stars plus an accessible `role="img" aria-label` built from
  a new `marketing.review_rating` site-text key (`"{rating} out of 5
  stars"`); renders nothing when the reviews list is empty (no heading or
  empty-state chrome), per the content gate. **Plain `comment` field, not
  richtext**: a review is a short, single-voice sentence, not formatted
  copy — richtext stays reserved for admin-authored body copy (articles),
  and giving a review markdown invites pasting more than a customer said.
  Real reviews are not available, so the seed (`seed_content.py`, About
  page, right after the existing `testimonials`/CEO-quote section) carries
  two obviously-placeholder rows ("Placeholder Reviewer" / "Placeholder
  Reviewer Two", comment text explicitly reads "this is placeholder
  content ... via the admin"). See
  `reports/LEC-2026-12-02-customer-reviews-section.md` for the full
  write-up; no bug was found in this session.

- 2026-12-02 (separate session): A new website ⇄ ProjectFlow quote
  integration was scoped. `docs/QUOTE_INTEGRATION_SPEC.md` (generic,
  multi-tenant) was reconciled against ProjectFlow's actual architecture
  (single-tenant, `Workspace`-organized Django app — not a generic PM
  system) into `docs/QUOTE_INTEGRATION_PLAN.md`. This turned out to be
  **PR3** of the paused program noted above (hide-prices/add-to-quotation):
  drafted **ADR-021** (`docs/decisions/ADR-021-quote-request-lifecycle.md`,
  Status: **Proposed, not yet accepted**) to unblock it — a new
  `QuoteRequest` model (pre-price ask) plus an `Order.kind` discriminant
  (`standard` vs. new `quote_fulfillment`, no payment states, never
  refund-on-cancel) rather than a second `Order`-shaped model or folding
  no-payment logic into existing `Order.status` values. Accepting a
  ProjectFlow-sourced quote creates the order directly, at the quoted
  price — no cart step at all. `docs/state-machines.md` updated with both
  new (proposed) rows per ADR-020's registry rule.

- 2026-12-02 (same day, continued): user approved and the backend was
  **implemented and tested** on branch `winston/LEC-111-quote-request-lifecycle`
  (commit `a4a607c`, local only, not pushed). ADR-021 is now **Accepted**.
  `Order` gained `kind` (`standard`/`quote_fulfillment`) and a `confirmed`
  status; `apps.orders.services.create_quote_fulfillment_order` places a
  no-payment order straight into `confirmed`, reusing stock reservation,
  `OrderEvent` history and the admin screens. New `apps.quote_requests` app
  holds the pre-price `QuoteRequest` lifecycle with its own table-and-door.
  `pm_client.py` is the (currently no-op, since no `PM_API_BASE_URL`/
  `PM_API_KEY` configured) transport seam for the real ProjectFlow call,
  modeled on `apps.payments.gateway`'s style. Full `api:verify` green
  (1164/1164 tests, 96.21% coverage). **Bug found and fixed during TDD**
  (not pre-existing): `respond_accept`'s first draft wrapped the whole
  function including the expiry check in one `@transaction.atomic`, so
  raising `QUOTE_EXPIRED` rolled back the `expired` status write along with
  it — split into a short expiry-only transaction plus a separate
  `_accept_locked` helper. **Not started yet:** all frontend work (quote
  form, `/quote/[token]` page, item-selection UI) and anything on the
  ProjectFlow repo side (other developer's track). ADR-022 (PR4,
  payments/pricing disposition) remains untouched. See
  `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md` and
  `reports/LEC-2026-12-02-quote-fulfillment-lifecycle-implementation.md`.

- 2026-12-02 (same day, continued further): built the staff **Quote
  requests admin inbox** on the same branch
  (`winston/LEC-111-quote-request-lifecycle`, commit `b8efd8f`, local only,
  not pushed). Backend: `AdminQuoteRequestListView`/`DetailView`/
  `CancelView` under `/api/v1/admin/quote-requests/`, gated by two new
  capabilities, `quote_requests.read`/`quote_requests.write`
  (`apps/accounts/capabilities.py`, editor and above — no capability
  existed for this app before). `services.staff_cancel` only works from
  `CANCELLABLE` (submitted/sent_to_pm/quoted); once ProjectFlow has quoted
  and the customer has responded, the admin can view but not act.
  Frontend: `apps/admin/src/features/quote-requests/` —
  `QuoteRequestsScreen` (list, status filter in the URL, same convention as
  Orders) and `QuoteRequestScreen` (detail: items, history, the one
  withdraw action with its own inline confirm step), both mirroring
  `OrdersScreen`/`OrderScreen` structurally. New sidebar entry "Quote
  requests". `npm run verify` and `api:verify` both green (1176/1176 API
  tests, 96.25% coverage; 276/276 storefront; 166/166 admin, 11 new).
  **Pre-existing gap fixed in passing (not introduced this session):**
  `OrderScreen.tsx`'s `MOVE_LABELS`/`STATUS_LABELS` maps were missing the
  `confirmed` status added by ADR-021 earlier the same day, which `tsc`
  only now caught because this session ran a full type-check across both
  admin and api-client — added `"Confirm"`/`"Confirmed"` entries. **Not
  started yet:** everything else noted above (storefront quote form,
  `/quote/[token]` page, quote-lookup page, ProjectFlow wiring, ADR-022).

- 2026-12-02 (same day, continued further still): built the **storefront
  request-a-quote form**, same branch (`winston/LEC-111-quote-request-lifecycle`,
  commit `7ca572e`, local only, not pushed). `/request-a-quote` — repeatable
  item rows (description, quantity, optional unit/catalogue-number/notes),
  an overall message, preferred currency — posting to the existing
  `POST /api/v1/quote-requests`; `/request-a-quote/:id` is the landing page
  after sending one. No price anywhere in this flow, by design (ADR-021).
  Signing in is required to submit, same rule as the cart, but nothing
  typed is lost: drafted items stay in local component state and
  `AuthPanel` renders inline rather than redirecting, mirroring Quick
  Order's pattern exactly (not the cart drawer's auto-replay-on-sign-in
  pattern, which needs a global store this form doesn't have). Added a new
  `quote.*` site-text area (`apps/api/apps/content/site_text.py`, ~45 new
  keys) and a `header.request_quote` nav link in `Navbar.tsx` — points at
  the new form rather than the WhatsApp quote link, which still exists
  unchanged. `packages/api-client/src/site.ts` gained `submitQuoteRequest`/
  `quoteRequest` wrappers and `QuoteRequest`/`QuoteRequestItem`/
  `SubmitQuoteRequest`/`QuoteRequestItemInput` type exports (no codegen
  needed — the OpenAPI schema already had these shapes from the backend
  session). `npm run verify` and `api:verify` both green (285/285
  storefront tests, 9 new; 1176/1176 API, 96.25% coverage; 166/166 admin
  unaffected). **Not started yet:** the customer-facing `/quote/[token]`
  accept/decline page (the big remaining piece — pricing a request and
  turning accepted lines into a `quote_fulfillment` order happens there),
  the quote-lookup page for a lost email, and ProjectFlow's own side of the
  integration (other developer's track).

- 2026-12-02 (same day, continued further still): built the customer-facing
  accept/decline flow, same branch (`winston/LEC-111-quote-request-lifecycle`,
  commit `8a570e2`, local only, not pushed). Rather than a separate
  `/quote/[token]` route, it extends the existing `/request-a-quote/:id`
  status page: the backend's `POST /quote-requests/{id}/respond` is
  session-authenticated against a UUID, not a bearer token in a URL, so a
  separate token-based page would not have matched the real contract. New
  unpriced `GET /api/v1/quote-requests/delivery-options?address_id=`
  endpoint, because checkout's own `delivery-options` requires and prices
  against a cart that quote acceptance never has (delivery on a
  `quote_fulfillment` order is always free). `AcceptDeclinePanel` reuses
  checkout's `AddressForm`/`useAddresses` and its address/delivery
  radio-list pattern directly. Partial acceptance is first-class: each
  priced item is its own checkbox + quantity field (defaulted
  checked/full), an unchecked item is simply excluded, and a typed
  quantity clamps to [1, quoted quantity] before submit. Decline takes an
  optional reason. 23 new `quote.*` site-text keys for the accept/decline
  copy. `QuoteRequestAcceptResult` is hand-typed rather than generated,
  since the respond view's `@extend_schema` documents only the
  decline-shaped response (a pre-existing gap from the earlier backend
  piece, worth fixing next time that view is touched, not addressed here).
  `npm run verify` and `api:verify` both green (20/20 storefront
  quote-requests tests, 11 new; 1180/1180 API, 96.26% coverage). See
  `reports/LEC-2026-12-02-storefront-quote-accept-decline.md`. **Not
  started yet:** the quote-lookup-by-email page
  (`docs/QUOTE_INTEGRATION_PLAN.md` section 4.2) and ProjectFlow's own
  side of the integration (other developer's track).

- 2026-12-03: A colleague shared a generic Claude artifact ("LEC Quote
  Integration") scaffolding a website⇄PM quote flow; investigation found it
  was already superseded by the real, merged LEC-111/ADR-021 work (above) —
  nothing from the artifact was adopted as-is. Built the one remaining item
  from `docs/QUOTE_INTEGRATION_PLAN.md` §4.2: the "lost-the-link" quote
  lookup page, `POST /api/v1/quote-requests/lookup` + `/request-a-quote/lookup`,
  by email + ProjectFlow's own `pm_reference` (not `id` — the UUID is never
  shown to a customer). Mirrors `apps.orders`' Order Lookup shape exactly
  (POST, same 404 for every kind of miss, its own throttle scope). LEC-113,
  branch `winston/LEC-113-quote-request-lookup`, **PR #76 pushed, not
  merged**. `npm run verify` and `api:verify` both green (1206/1206 API,
  96.28% coverage). See
  `reports/LEC-2026-12-03-quote-request-lookup-page.md`. **Open thread for
  next session:** ProjectFlow's task board still shows `ef930e84` ("Replace
  Add to Cart with Add to Quotation") and `041a028b` ("Remove Product
  Prices") as IN_PROGRESS, even though the 2026-11-30 note below says PR1/PR2
  were done locally — worth confirming they actually merged before trusting
  that note. `facfffbe` ("Route Quotation Requests into Project Flow") and
  `1fa0882a` ("Redirect Quotation Requests to a Request Form or WhatsApp")
  are still TODO on ProjectFlow and their exact scope (vs. what's already
  shipped) wasn't confirmed this session.

- 2026-12-03 (same day, continued): the open thread above turned out to be
  real — `ef930e84` ("Add to Quotation" wording) and `041a028b` ("Remove
  Product Prices") had been built and fully verified back on 2026-11-30 but
  their commits were never reachable from `origin/main`
  (`git merge-base --is-ancestor` confirmed it), despite showing
  IN_PROGRESS on ProjectFlow for three days. Rebased both branches onto
  current `main` (18 commits ahead of their old base, including the whole
  LEC-111 quote-request lifecycle), resolved one real conflict in
  `CartLines.tsx` (LEC-106's `StockPill` swap vs. LEC-109's scroll-reveal
  hook relocation — kept both, dropped the now-unused `formatMoney`
  import), re-verified, and shipped as **PR #77** and **PR #78**, both
  merged on the user's explicit per-PR ask. Both ProjectFlow tasks now
  DONE. **A near-miss worth remembering:** a shortcut of symlinking
  `node_modules` into the branches' leftover worktrees (instead of a clean
  `npm install`) produced two loaded copies of React and a test failure
  that looked exactly like a real duplicate-accessible-name defect; a clean
  install and a properly-captured exit code (not piped through `tail`,
  which reports the pipe's exit status, not the real command's) showed both
  branches fully green. See
  `reports/LEC-2026-12-03-rebase-merge-pr106-pr107.md`.

- 2026-12-03 (same day, continued further): user reported the cart/quotation
  drawer still titled "Your cart" with other leftover "cart" wording, and
  that it opened on every single signed-in "Add to Quotation" click even
  while still browsing. LEC-107 (merged above) had only renamed the add
  button's own three keys and test; the rest of `site_text.py`'s `cart.*`
  block (title, breadcrumb, empty states, clear/remove, summary heading)
  and Quick Order's `quick.add_one`/`quick.add_many`/`quick.sign_in` keys
  were untouched. Finished the rename across `site_text.py` + exported
  `site-text.json`, fixed every test asserting the old strings
  (`shop-card.test.tsx`, `quick-order.test.tsx`, `cart-page.test.tsx`), and
  stopped `AddToCart.tsx`'s signed-in path from calling `openCart()` on
  success — the drawer link and the under-button "N in your quotation
  list" confirmation remain available without forcing it open after every
  add. Left `cart.checkout`/`cart.proceed` wording unchanged (still
  "Checkout"/"Proceed to checkout") since the priced checkout/payment flow
  underneath is unaffected by LEC-106/107, only price display was hidden —
  **not yet explicitly confirmed with the user, worth asking if this comes
  up again.** Quick Order's own bulk-add still opens the drawer
  deliberately, since checking+adding many lines at once is a different,
  one-shot action from a per-item shop-card add. Shipped as **LEC-114**,
  branch `winston/LEC-114-finish-quotation-wording-rename`, **PR #79
  opened, not merged**. `npm run verify` (318+11 tests) and `api:verify`
  (1208 tests, 96.29% coverage) both green. See
  `Frontend_and_UI/LEC-2026-12-03-incomplete-cart-to-quotation-rename.md`.

- 2026-12-03 (same day, continued further still): user made the "PR4/ADR-022"
  call ADR-021 had left open, directly: **the cart is the quotation now** (no
  separate request-a-quote form for its lines) and **checkout/payments are
  being removed entirely for customers**, not kept alongside quote
  fulfilment. Entered plan mode given the size/irreversibility; one Explore
  agent first confirmed the entire ADR-021 quote-fulfillment backend
  (`Order.kind=quote_fulfillment`, `create_quote_fulfillment_order`, the
  full `QuoteRequest` lifecycle) was **already merged on `main`** (PR #74),
  which turned this into wiring, not building. Split the work into two
  plans and shipped **Plan A only**: `quote_requests.services.submit_from_cart`
  + `POST /api/v1/quote-requests/from-cart` turns the signed-in buyer's cart
  lines directly into a `QuoteRequest` (every item carries a real SKU, never
  free text, so it can't hit `ITEM_NOT_RESOLVABLE` at accept time), the cart
  is cleared, and the drawer/page's "Checkout" button becomes "Send
  quotation request," landing on the existing quote-request status page.
  Shipped as **LEC-115**, branch `winston/LEC-115-cart-to-quotation-request`,
  **PR #80 opened, not merged**. `npm run verify` (321+11 tests) and
  `api:verify` (1216 tests, 96.28% coverage) both green. **Branched from
  `main`, not from #79 (LEC-114, still unmerged) — had to cherry-pick
  5dbb829 onto this branch first** or the old "Checkout"/"View cart"
  wording would have shipped again; the PR body notes the combined diff.
  See `reports/LEC-2026-12-03-cart-to-quotation-request-plan-a.md`.

- 2026-12-03 (same day, continued): **Plan B shipped** — `docs/decisions/
  ADR-022-retire-customer-checkout-payments.md`, removing the public
  checkout/payment write surface (`CheckoutValidateView`, the standard
  checkout's `DeliveryOptionsView`, `OrderListCreateView`'s `POST`,
  `PaymentInitiateView`'s route; storefront `/checkout`, `CheckoutPage`,
  `PayPanel`). Pre-flight production check found one real
  `Order(kind=standard, status=pending_payment)` (`LEC-2026-001008`, a test
  order) — user said "cancel it," done via `orders.services.transition`
  over SSH, not a direct DB edit. **Grepped for remaining callers before
  deciding what counted as "the write path" vs. "the data":**
  `apps.orders.checkout` (`quote`/`delivery_options`) and
  `services.place_order` had zero callers left once the views were gone,
  so deleted outright (with their four orphaned serializers), rather than
  left as dead code — a narrower reading of "gate don't delete" than the
  original ADR-021 framing implied. `apps.payments.services.initiate` was
  kept despite also having no remaining public caller, because it's part
  of `apps.payments`, which the ADR keeps in full — a deliberate
  asymmetry, not an oversight. `test_checkout.py` and
  `test_checkout_concurrency.py` deleted in full (nothing reachable left
  to assert on); six route-dependent tests removed from
  `test_payments.py`, the rest kept. Shipped as **LEC-116**, branch
  `winston/LEC-116-retire-customer-checkout-payments`, **PR #81 opened,
  not merged**. `npm run api:verify` (1161 tests, 95.68% coverage) and
  `npm run verify` (289+11 tests, both builds, secret scan, content/
  UI-text gates) both green. See
  `reports/LEC-2026-12-03-retire-customer-checkout-payments-plan-b.md`.

## Map

- `architecture/` — not yet filled in beyond this file; the project's own
  `CLAUDE.md` is the current source of truth for architecture rules
  (frontend, backend, admin, catalogue, inventory, checkout, payments,
  theming, media, cart, order lifecycle — all documented there in detail).
  Fill `architecture/*.md` here only when a note would otherwise force
  re-reading `CLAUDE.md` + code every session; don't duplicate it wholesale.
- `decisions/` — see below; kept empty except where a real decision was
  made in a session (not code-derivable).
- `implementation/` — not yet filled in.
- `prompts/significant-tasks.md` — not yet filled in.
- `change-history/` — not yet filled in; add an entry only when it would
  otherwise take a git-log dig to reconstruct "how did we get here."

- 2026-12-02 (same day, continued further still): reviewed and merged PRs
  #69 (LEC-096, hero photo slideshow at an admin-set speed + one product
  per row on a phone), #70 (LEC-095, Tynwald branch), #71 (LEC-094,
  partner names under their logos), and #75 (process-rule change below) —
  all now on `main`. Caught via `/code-review medium` across #69/#70/#71
  before merging: two hand-written branch-city strings in
  `seed_content.py` were left stale after PR #70 added the Tynwald branch
  (fixed on that PR's branch; see
  `Frontend_and_UI/LEC-2026-12-02-tynwald-branch-count-stale-copy.md`).
  PR #69 had a real merge conflict against `main` (its branch predated the
  LEC-109 `useReveal` relocation and the catalogue-grid scroll-reveal
  work) — resolved by keeping PR #69's one-per-row mobile grid while
  restoring the `index` prop main's reveal animation needs, and letting
  the superseded `useSlideRotation.ts` stay deleted in favor of PR #69's
  `useSlideshow.ts`. **A real mistake made and caught in this session:**
  the first merge-conflict-resolution push left `useSlideshow.ts`'s fixed
  import (`./useReveal` → `@/hooks/useReveal`) edited in the working tree
  but un-staged, so the merge commit silently kept the broken import — CI
  caught it (`tsc` `TS2307: Cannot find module './useReveal'`), fixed with
  a follow-up commit, and re-verified green before merging. Lesson: after
  resolving an edit to a file during a merge that wasn't itself a
  conflict (no `<<<<<<<` markers), it still needs an explicit `git add` —
  the merge machinery doesn't restage an unconflicted file's working-tree
  changes.
- 2026-12-02 (same day, continued further still): at the user's request,
  `CLAUDE.md`'s Process section rule changed from a blanket "never merge
  your own PR" to: an agent may merge a PR it opened or pushed to, once
  the user has explicitly asked, in that session, for that specific PR to
  be merged (no carry-over from a standing or earlier-session approval,
  and still pause if review/CI looks unresolved). Shipped as its own PR
  (#75, `winston/LEC-112-self-merge-process-rule`) and merged first, before
  using that permission on #69/#70/#71 above. **Important for future
  sessions:** this is a narrower exception, not a blanket license — still
  ask before merging anything not explicitly named in the current session.

- 2026-12-17: Built "Add Quotation Generation from Cart" (ProjectFlow
  `d8d26790`) — a signed-in customer can download a PDF quotation generated
  from their live, priced cart (products, quantities, prices/totals, company
  letterhead, a persistent quotation number, a validity period, and the
  `/p/terms-and-conditions` CMS page's T&Cs). This is unrelated to, and does
  not touch, the reverted ADR-021/022 `quote_requests` no-price lifecycle —
  it's a document export on top of the live priced cart/checkout restored in
  PR #82. New `apps/api/apps/quotations` Django app mirrors `apps.orders`'s
  patterns (UUIDv7 PKs, selectors/services split, Postgres number sequence);
  PDF rendered with `reportlab` (chosen over `weasyprint` — no CSS layout to
  reproduce, no new system libs needed). Every generation call writes a new
  immutable `Quotation`+`QuotationLine` snapshot (frozen prices/number,
  re-rendered at current letterhead/terms on each download) rather than
  mutating one record. Frontend: "Download quotation (PDF)" button added to
  `CartPage.tsx` only (not `CartDrawer.tsx` — page is the natural
  review-before-paying moment). `npm run verify` (298+11 tests, both builds,
  content/ui-text gates) and `npm run api:verify` (1167 tests, 96.11%
  coverage) both green. **Merged to `main` as PR #91 (`8f6beb7`), user
  explicitly requested push + PR + merge.** **Open decisions for next
  session:** whether to seed a default `quotation-validity-days`
  `SiteSetting` in `seed_content.py` (currently falls back to an unseeded
  14-day code constant) and whether the drawer should also get the download
  action. **Deployed to production** via `./deploy.sh` (`lec_api`,
  `lec_worker`, `lec_beat`, `lec_biotech_ascend` all recreated and healthy;
  `quotations.0001_initial`/`0002_quotation_number_sequence` confirmed
  applied via `showmigrations` on the live DB; `lecbiotec.com` responds
  200). VPS disk now at 83% used / 24G free on `/` (was 57%/60G free on
  2026-12-04) — worth watching, no action taken this session beyond noting
  it. See `reports/LEC-2026-12-17-cart-quotation-pdf.md`.
- 2026-12-17 (same day, continued): while merging PR #91, found GitHub
  Actions CI is **blocked account-wide by a GitHub billing failure** — every
  job on every workflow run fails in ~2 seconds with "recent account
  payments have failed or your spending limit needs to be increased," before
  any real build/test step runs. Unrelated to `chemglee-vps` and to the
  repo's own workflow files, which are fine. Local `npm run verify` /
  `api:verify` were fully green for the same commit, so merged with the
  user's explicit approval rather than waiting on a CI gate that cannot turn
  green until billing is fixed. **Important for future sessions:** until the
  user resolves GitHub billing, every PR on this account will show false-red
  CI checks — don't read that as a real regression; check
  `gh run view <run-id>` for the billing annotation before assuming the code
  broke something, and ask before merging past it each time (this is not a
  standing approval). See
  `DevOps_and_Infrastructure/LEC-2026-12-17-github-actions-billing-blocked-ci.md`.

## Known gaps / don't trust this for

This memory folder was just created (2026-11-24) and is close to empty.
For anything architectural, trust the repo's own `CLAUDE.md` over this
file until these folders are filled in from real sessions. Don't assume
absence of a note here means absence of a constraint — check `CLAUDE.md`.

## Related

- Bug/issue log entries for this project: `SOFTWARE-ENGINEER` technical-
  area folders, filename prefix `LEC-`.
- Reports: `SOFTWARE-ENGINEER/reports/`, filename prefix `LEC-`.
