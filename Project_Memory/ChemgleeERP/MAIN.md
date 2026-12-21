# ChemgleeERP — Memory Index

**Last updated:** 2026-12-22 (PR #15 split into six PRs, #16–#21 — see Current state below)

**Previously (2026-12-16):** all 23 assigned ChemgleeERP ProjectFlow tasks now DONE, 12 independently re-verified
by running their real test suites, not re-trusting an earlier spot-check; **branch workflow changed 2026-12-16:
work happens on a personal `master` branch (not `experimental`), landing via PR to `main` — see `CLAUDE.local.md`
in the repo, gitignored, not shared with other devs**; note below that this index is stale relative to the old
`experimental`'s later ADR 0061/0062 recall work and ADR 0102-0125, found only during this session)
**Project repo:** `/home/shadowe/Projects/ChemgleeERP` (`github.com/winstonjthinker/ChemgleeERP`)
**One-line what-it-is:** A clean-room Django modular-monolith + React/TypeScript ERP for a chemicals/detergent manufacturer replacing Odoo, with a single immutable general ledger, REA shadow reconciliation, and an independent accounting verification oracle.

> **Canonical in-repo memory:** This repo also maintains a rich in-repo memory at `/home/shadowe/Projects/ChemgleeERP/memory-intelligence/MAIN.md` (architecture docs, ADRs `0001`–`0021`, roadmap, and `requirements-2026-12-09.md`). Keep this central index synced with it.

## What this project is
ChemgleeERP replaces an Odoo 19 setup whose financial statements, provenance, payables/receivables, and analytics could not be trusted. Every operational module posts through one balanced, hash-chained `ledger` engine (`ledger.public.post_entry`), mirrored in a `rea` shadow ledger and checked by an independent double-entry oracle (`backend/verification/`) on both SQLite and PostgreSQL in CI.

## Current state
- **2026-12-22 — PR #15 reviewed against the Principal Engineer code-review guide, then split into six PRs
  (#16–#21), left open.** PR #15 (264 files, +4891 lines, `experimental` → `main`) was reviewed using
  `Principal_Engineer/engineering-guides/24. Code Review.md` directly (not the `/code-review` skill, which is
  narrower — bug-focused only, no CRS scoring/DORA metrics/migration-lock checklist) at the user's request.
  The guide's own 400-line defect-detection cliff made the whole-PR size itself a finding; user chose to split
  rather than merge whole. Split into 6 PRs along the 6 ADRs the PR's description already organized commits
  by: #16 (ADR 0154, to-invoice), #17 (ADR 0156, stock take), #19 (ADR 0155, tests-in-container) — all three
  independent; #18 (ADR 0157/0158, accounting workspace) stacked on #16+#17; #20 (ADR 0160, money invariants/
  mutation testing) stacked on #19; #21 (ADR 0159, responsive/touch) stacked on #16+#17+#18. Two real bugs
  found and fixed while verifying the split, both introduced within PR #15 itself: a missing capability check
  on `CountSheetView.post` (PR #17) repeating the PR #13 auth-ordering pattern, and a module-boundary violation
  — `apps.inventory`'s new stock-valuation property test imported `apps.sales.domain.rules` directly, caught by
  `lint-imports` (PR #20), fixed by moving the two generic allocation helpers (`cumulative_share`,
  `take_latest_first`) into `kernel.money`. PR #15 stays open (commented with the breakdown) until all six
  land, then closes without merging. Full detail:
  `reports/ChemgleeERP-2026-12-22-pr15-split-into-six.md`; bug logs:
  `Backend_and_API/ChemgleeERP-2026-12-22-stock-count-sheet-auth-after-validation.md` and
  `Architecture_and_Design/ChemgleeERP-2026-12-22-inventory-test-imported-sales-domain-directly.md`. Deferred:
  merging the six PRs in dependency order, closing #15, resetting local `experimental` to track `main` again.
- **2026-12-17 — PR #13 and PR #14 reviewed and merged into `main`.** `/code-review medium` against both open
  PRs found 3 "important" bugs in PR #13 (monthly statement pack): aged receivables/payables used today's
  date instead of the pack's period end, `--if-due` never retried a failed email send (and reported success
  anyway), and two new POST views checked capability after request validation instead of before. All three
  fixed, verified (`apps/reporting` 55/55, `ruff`/`lint-imports` clean), commit `f469c32` on `master`. PR #14
  (180+ files: SPC restarts, accounting workspace, sales tracking) had only two nits, no fixes needed. GitHub
  Actions CI was blocked on both PRs by the same account-level billing failure as LEC Biotec earlier
  2026-12-17 (not a code issue) — merged past it with explicit user approval, using local test runs in place
  of CI. Merging #13 first created a conflict in `purchasing/selectors/analytics.py` against #14 (both
  branches had independently touched `vendor_delivery`'s median-dedup); resolved by merging `origin/main`
  into `experimental` locally, keeping `main`'s cleaner version, re-running `apps/purchasing` tests (99
  passed), then completing #14's merge. Full detail: `reports/ChemgleeERP-2026-12-17-pr-review-and-merge.md`;
  bug log: `Backend_and_API/ChemgleeERP-2026-12-17-monthly-statement-pack-date-auth-retry-bugs.md`. Deferred:
  monitoring/alerting on failed statement-pack sends, a pre-existing concurrent-send race, two PR #14 nits
  (concurrent-approval race in `catalogue.py`, loose route-prefix match in `useBack.ts`).
- **2026-12-16 — All 23 assigned ChemgleeERP ProjectFlow tasks now DONE.** The 12 items the spot-check fork
  claimed were already built were independently re-verified (not trusted on the fork's word): backend venv
  activated, each item's real pytest module run and required to pass green, Stripe gateway and payroll-hook wiring
  read to confirm they're real integrations, not stubs. All 12 held up with no regressions. Full detail:
  `reports/ChemgleeERP-2026-12-16-final-backlog-verification.md`. No code changes in this pass — verification only.
- **2026-12-16 — Backlog-wide spot-check (13 items) + POS PWA built.** A fork audited 13 remaining backlog items;
  12 were already fully built (detergent demo catalogue, goods-receipt lot/expiry capture, Odoo partner importer,
  multi-currency realised/unrealised FX, tender tracking + templates + email, sales commissions, AI insights, CRM
  loss reasons/Google Calendar/email campaigns, an e-commerce storefront with Stripe Payment Element, performance
  reviews, fleet/cleaning logs). The one real gap — POS installability — was built: `vite-plugin-pwa`, an
  app-shell-only service worker (API/BFF traffic explicitly excluded from the navigate fallback, so an installed
  POS never shows stale stock/prices offline), and a generated icon set. `pos_session_open`'s phone reminder and
  FEFO lot picking were already in place. Commit `3e966d6` on `master`, included in open PR #13. Full detail:
  `reports/ChemgleeERP-2026-12-16-pos-pwa-installability.md`. Deferred: icons are an upscaled placeholder from the
  existing low-res brand mark; no custom install-prompt UI.
- **2026-12-16 — WP-E credit balances/refunds: audited, already fully built.** Customer/vendor advances
  (`apps.accounting.models.Advance`/`AdvanceApplication`, decision 0025), apply/refund service with idempotency
  (ADR 0070/0071), foreign-currency handling with realised FX (ADR 0031), accurate aged AR/AP netting unapplied
  advances, and a frontend `PartnerBalancesPage` with Apply/Refund modals, all pre-existing. 40/40 relevant tests
  pass. No code changes made. Full detail: `reports/ChemgleeERP-2026-12-16-credit-balances-wp-e-audit.md`.
- **2026-12-16 — WP-D roles admin UI: audited, already fully built.** `Role` is data-backed
  (`apps.identity.models.Role`), with full create/update/activate/deactivate service + API, idempotent default-role
  seeding synced on every `post_migrate`, and a frontend `RolesPage`/`RoleEditorModal` (capability catalogue by
  module, live segregation-of-duties warnings) plus user role assignment on `UsersPage`. 25/25 identity role tests
  pass. No code changes made. Full detail: `reports/ChemgleeERP-2026-12-16-roles-admin-ui-wp-d-audit.md`.
- **2026-12-16 — experimental merged into main; branch workflow changed:** `experimental` (292 commits ahead) was
  merged into `main` via PR #12 so `main` reflects current reality. Going forward, work happens on a personal
  `master` branch (rebased onto `main`, pushed to `origin/master`), landing on `main` via PR — never a direct push to
  `experimental` or `main`. This override lives in the repo's gitignored `CLAUDE.local.md` (not the shared
  `CLAUDE.md`, left untouched so other devs/agents are unaffected).
- **2026-12-16 — WP-C critical alerts engine & KPIs:** audited the task's six named pieces (in-app pop-ups, mobile
  reminders, alerts for expiring stock/low stock/overdue follow-ups/tender deadlines/overdue invoices, executive
  KPIs, monthly statement pack). Five already existed (`AlertBell.tsx` pop-ups, ADR 0076 phone reminders, all five
  alert rules in `DEFAULT_RULES`, the exec dashboard's KPI set in `bff/composers/dashboard.py`). Built the one gap —
  a monthly statement pack (balance sheet, P&L, aged receivables/payables, emailed monthly) — by copying the daily
  activity report's config/idempotency/management-command shape into `apps.reporting`. Also fixed an unrelated
  float-money guardrail failure found while verifying (`apps/purchasing/selectors/analytics.py`, from concurrent
  ADR 0124 work). Commits `aca39b1` (float fix), `a7e69d1` (feature) on `master`; PR #13 (`master` → `main`) open,
  not yet merged. Full detail: `reports/ChemgleeERP-2026-12-16-monthly-statement-pack-wp-c.md`; bug logs:
  `Backend_and_API/ChemgleeERP-2026-12-16-purchasing-analytics-float-money.md` and the overdue-follow-up entry below.
  Deferred: no frontend settings screen for the pack's recipients (same gap as the daily report).
- **2026-12-16 — WP-C WhatsApp outbound reminders:** audited the task's four named categories
  (alerts, follow-ups, deadlines, daily digests) against the actual code. Three were already
  fully wired from earlier concurrent work (ADR 0076 general critical-alert phone reminders,
  `tender_deadline`'s own `phone_reminder` flag, and the daily-digest WhatsApp send in
  `performance/services/reports.py`). The one real gap: `overdue_follow_up`'s `AlertRule`
  default never set `phone_reminder=True`, so an overdue client follow-up never phoned the
  owning salesperson even with a WhatsApp number linked. Fixed with a one-line default flip +
  regression test (TDD: red then green). Commit `8181f3c` on `experimental`, rebased onto a
  large batch of concurrent ADR 0116–0124 work (zero conflicts), pushed as `d882a27`. Full
  detail: `reports/ChemgleeERP-2026-12-16-whatsapp-outbound-reminders-wp-c.md`; bug log:
  `Backend_and_API/ChemgleeERP-2026-12-16-overdue-follow-up-never-phoned.md`. Deferred:
  `overdue_receivables` also lacks `phone_reminder=True` but wasn't named in this task's scope;
  already-provisioned `AlertRule` rows in a running environment won't pick up the new default
  retroactively (needs an explicit `update_rule` call).
- **⚠ This index is stale beyond PR #10.** `experimental` is ~217 commits ahead of the `main`/`experimental` state this
  file otherwise describes, including full recall tooling (ADR 0061 recall check + banner, ADR 0062 recall contact
  log + `notifications.recall_open` + BFF customer naming) that supersedes the "recall report... pending" framing
  below and in ADR 0014. Discovered 2026-12-15 while starting the ProjectFlow WP-A backlog; treat every bullet
  below PR #10 as orientation only until a session reconciles this file against `git log origin/experimental`.
- **2026-12-15 — WP-A lots phase 2 (ADR 0014), demo-tracking gap:** almost everything ADR 0014 phase 2 asked for was
  already built and tested on `experimental` (FEFO, expiry, genealogy trace, and — per the staleness note above —
  the full recall workflow via ADR 0061/0062). The one real gap: `seed_demo` never created a single lot (`RM-LABSA`,
  `FG-BLC25` stayed `tracking="none"`). Closed with a TDD test (`demo/tests/test_seed_demo.py::_lots_trace_a_real_recall`)
  and a small demo-flow change (`assign_legacy_lot` on opening stock, a lot on the PO2 LABSA receipt, a lot on the one
  FG-BLC25 batch). Also found and fixed, while verifying with the full suite, an unrelated pre-existing test bug (a
  helper in `test_effectiveness.py` assumed it was the only caller of `effectiveness()` after the `plant` fixture).
  Commits `7e84a5c` (feature), `64a95d4` (bug fix) on `experimental`, pushed. Full detail:
  `reports/ChemgleeERP-2026-12-15-demo-lot-tracking-wp-a-lots-phase-2.md`; bug log:
  `Backend_and_API/ChemgleeERP-2026-12-15-test-effectiveness-helper-reuse-bug.md`. Deferred: a frontend Lots
  list/detail page (zero lot-aware UI exists outside the recall banner/contact log) and POS lot UI.
- **2026-12-15 — WP-A partial fulfilment (ADR 0015), demo-tracking gap:** same pattern as lots phase 2 above — ADR
  0015 (partial delivery/invoice, partial receipt with backorder, partial production, "cents always close") was
  already fully built and unit-tested; the demo seed had never once left a delivery, receipt or production batch
  partial. Closed with a TDD test (`demo/tests/test_seed_demo.py::_partial_fulfilment_flows_exist`) and three new,
  self-contained demo documents (SO9 partially delivered/invoiced, PO7 partially received with a backorder, a
  second FG-FLP20 MO partially produced). This immediately surfaced a real, previously-invisible bug: the
  sales-performance `invoiced` dashboard figure summed the whole order total instead of the actual invoiced amount
  on a partial invoice (latent since ADR 0015 was built — no order had ever been invoiced for less than its total
  before). Fixed in its own commit. Commits `9d70ee2` (bug fix), `599b8f7` (the demo feature that found it) on
  `experimental`, pushed. Full detail: `reports/ChemgleeERP-2026-12-15-demo-partial-fulfilment-wp-a-adr-0015.md`;
  bug log: `Backend_and_API/ChemgleeERP-2026-12-15-sales-performance-invoiced-overstated-on-partial-invoice.md`.
- **2026-12-15 — WP-A packaging and packing (ADR 0022), demo-tracking gap:** same pattern again — packaging
  (bottle→case→pallet conversions) and `kind="packing"` BoMs (bulk + bottles/caps/cartons → packed units, run as
  an MO on the PACK work centre) were already fully built and unit-tested; nothing in the demo ever defined a
  packaging or ran a packing MO. Closed with a TDD test (`demo/tests/test_seed_demo.py::_packaging_and_packing_are_exercised`)
  and a new, self-contained retail line (`BK-DWL` bulk liquid, `FG-DWL750` 750 mL bottles sold by the `CS12` case).
  Surfaced a real bug: the demo never called `inventory.install_standard_units()`, so `pc`/`kg`/`L` could end up
  non-convertible depending on migration timing — invisible until the first packaging definition. Fixed in its own
  commit. Concurrent upstream work (ADR 0102-0109: documents craft, home dashboard, win-rate stats, a project-guard
  hook) landed on `experimental` twice during this task; rebased cleanly both times, re-verified, no conflicts.
  Commits `799211c` (units bug fix), `b88f5a5` (the packaging/packing demo feature) on `experimental`, pushed.
  Full detail: `reports/ChemgleeERP-2026-12-15-demo-packaging-and-packing-wp-a-adr-0022.md`; bug log:
  `Backend_and_API/ChemgleeERP-2026-12-15-demo-units-seeded-as-non-convertible-other-category.md`. Deferred: the
  three original finished goods still mix and fill in one step rather than a genuine bulk/pack split.
- **2026-12-15 — WP-A batch shifts and partial production:** verification only, no fix needed. Shift tracking
  (day/night/overnight, ADR 0022 §7) is fully built and tested; partial production was already closed out in the
  ADR 0015 task above. A test expecting an OVERNIGHT-shift gap turned out green on the first run — the demo's
  forward-only simulated clock already drifts at least one batch (`MO-0001`) past 22:00 organically. Locked that
  in with a regression test (`_shifts_are_exercised`) rather than leaving it an unverified accident. Commit
  `865007a` on `experimental`, pushed as `0de8f04` after a rebase onto concurrent upstream ADR 0109-0111 work.
  Full detail: `reports/ChemgleeERP-2026-12-15-batch-shifts-and-partial-production-wp-a.md`.
- **2026-12-15 — WP-A manufacturing ledger (final WP-A task):** verification only, no fix needed. The manufacturing
  ledger (production cost per MO and batch tied to GL 1210/5300/5310/5000) is fully built — selector, two
  reporting endpoints, a full frontend page — and already has real, correctly-tied data across the whole demo
  history. A test expecting a gap passed on the first run. Locked in with a regression test
  (`_manufacturing_ledger_has_real_data`). Commit `6e24fc8` on `experimental`, pushed as `e65abbc` after a rebase
  onto concurrent upstream work that added a ruff linter (ADR 0114) mid-session — verified clean against it.
  **WP-A is now complete** (lots, partial fulfilment, packaging/packing, batch shifts, manufacturing ledger — five
  ProjectFlow tasks). Full detail: `reports/ChemgleeERP-2026-12-15-manufacturing-ledger-wp-a-final.md`.
- **2026-12-15 — WhatsApp bot (formulas, staff, quick overviews):** the bot itself (Django `bff/composers/whatsapp.py`
  menu tree + Node.js `whatsapp-bot/` transport) was already fully built and tested, but no administrator could
  ever link a WhatsApp number to an account — `identity.User.whatsapp_number` had a read-only resolver and no
  write path anywhere. Added `identity.services.access.set_whatsapp_number` + `POST
  /identity/users/{id}/whatsapp` (identity.manage, E.164 validated, unique), exposed via `identity.public`. Linked
  two demo users (farai, chipo) through it and added a demo-seed test driving the real signed `POST
  /bff/v1/whatsapp/interact` contract through home, formulas, staff directory and overview KPIs. Commits
  `52d7c80`/`63c284c` on `experimental`, pushed as `a675bb4`. Full detail:
  `reports/ChemgleeERP-2026-12-15-whatsapp-bot-formulas-staff-overview.md`; bug log:
  `Backend_and_API/ChemgleeERP-2026-12-15-whatsapp-bot-had-no-way-to-link-a-number.md`.
  **Follow-up (not done):** no Settings/Staff-directory UI control yet calls this endpoint — API-only today.
- **Branch state (PR #10, now superseded by ~217 later commits — see staleness note above):** PR #10 (`experimental` → `main`, "Ledger views, payment terms, manufacturing OEE and unbuild, waiting deliveries, analytics in every module") was reviewed pre-merge (`code-review` at `high`, `--comment`) and **merged to `main`** on 2026-12-13T16:27:23Z as `2dceb02`. Covers General Ledger views, Accounting Journals dashboard, payment terms with instalments (ADR 0046), customer debit notes (ADR 0047), manufacturing Unbuild (ADR 0048), lot choice when weighing (ADR 0049), OEE per work centre/plant (ADR 0050), OEE target/trend (ADR 0051), Unbuild by formula (ADR 0052), planned time per work centre (ADR 0053), sales confirming-creates-delivery/waiting deliveries (ADR 0054), and per-module Analytics pages on Apache ECharts (ADR 0055). The review found 3 real bugs (none architectural): CRM analytics bucketing Won leads by `close_date` instead of an actual won-transition timestamp, aged-balances FX currency buckets not summing exactly to the GL total on instalment terms, and a missing no-op guard on the payment-term setter. While verifying the fixes with the full test suite, also found and fixed an unrelated, pre-existing, date-drift-triggered bug in the demo seed (`demo/flows.py`'s `bill()` helper never recorded the ADR 0033 supplier tax invoice reference) — confirmed via a `git worktree` diff against `main` that this predated PR #10. All 4 fixes committed individually and pushed immediately. **GitHub Actions CI could not run at all** on this push — `gh run view` showed a billing/spending-limit block on the repo owner's account, not a test failure — so the merge was done manually (`gh pr merge --admin`) on the strength of local verification (`pytest -q` exit 0, `lint-imports` 29/29, clean `makemigrations --check`) after explicit user sign-off to skip CI. Full detail: `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md`.
- **Known open issues (unresolved, found during this session, not yet fixed):**
  - Frontend login bug: clicking a demo-staff picker fills the login form correctly, but submitting with the prefilled credentials fails to route into the app. Backend login API and the Vite dev-proxy + CSRF flow both work correctly via direct `curl` replication, so the bug is suspected to be a live-browser-only runtime issue that needs a connected Chrome session to reproduce and diagnose — not yet done.
  - WhatsApp coverage gap: the sales module's "Send quotation" dialog offers an Email/WhatsApp channel choice, but `apps.sales.services.quotations.send_quotation()` only flips state and publishes an event — it never calls `apps.messaging.public.send_email`/`send_whatsapp` for either channel. A separate, working, PDF-rendering send path exists at `apps.documents.services.documents.email_quotation()` (email-only), but it isn't what the frontend dialog calls. Blocked by a module-layering constraint: `apps.documents` already imports `apps.sales.public`, so `apps.sales` cannot import `apps.documents.public` without creating an import cycle `.importlinter` would reject — the real fix needs to live in `documents` (or a layer above both), not inside `sales`. Needs a decision on approach before fixing.
- **Prior branch state:** PR #9 (`experimental` → `main`, "Odoo comparison round 2, Chem-Glee brand UI and ZEST data", 17,398 additions/1,068 deletions) was reviewed pre-merge (`code-review` at `high`) and **merged to `main`** on 2026-12-12T09:45:15Z. The review found six real bugs (none architectural, so no deviation from ADRs and no PR comments were needed): a REA/payables desync on returns of zero-priced bill lines (purchasing), a missing ADR-0041 later-run guard on commission recompute, a Docker Compose healthcheck probing a stale database name, a stale bank-import preview letting Import stay enabled against unchecked inputs, a vendor-price modal carrying over stale form state, and (found only after push, via CI's dedicated `backend (postgres)` job) a cross-database Decimal-scale formatting bug in fleet cost reporting — verified against a real local `postgres:17-alpine` container before the final push. All six were fixed directly, each in its own commit, pushed immediately per the user's standing request for continuous visibility. Full detail: `reports/ChemgleeERP-2026-12-12-pr9-code-review-and-merge.md`.
- **Prior branch state:** PR #1 (`experimental` → `main`) was merged on 2026-12-09 (`a823423`). PR #2 (`experimental` → `main`, 388 files, +28,613/-576) was reviewed pre-merge (`ChemgleeERP-2026-12-11-pr2-discovery-brief-code-review.md`), which found 14 confirmed issues: the correctness/validation ones (gateway payout idempotency/locking, transactional-email double-send race, mid-campaign template deactivation, purchasing variance-split rounding, and five frontend loading-state/validation gaps) were fixed directly on `experimental` (commits `28ddd2e`…`cae04f8`) with `lint-imports`/`pytest`/`npm typecheck`/`npm lint`/`npm build` all green, then **merged to `main`** on 2026-12-11T13:35:44Z with all CI checks passing. Three remaining items are architectural decisions, deliberately left unfixed: CRM discount rates/credit limit hardcoded instead of configuration (violates this repo's own "rates are configuration, not code" rule), dead `sales.public.record_quotation_event` hook (never implemented), and ledger vs. accounting "wrong side of control account" selectors being uncross-checked. These were briefly filed as GitHub issues `#3`–`#5`, but per user preference findings stay on the PR where they were found rather than as separate issues, so the issues were closed and the same three findings were consolidated into one comment on PR #2 (`#issuecomment-7622631490`).
- **Core ERP built & verified:** `identity`, `crm`, `sales`, `inventory` (lots core), `purchasing`, `manufacturing` (BoM/formulas, ADR 0018), `pos` (posting done), `ledger` (hash v2 + DB immutability triggers), `accounting` (AR/AP, fiscal years), `rea`, `payroll` (Zimbabwe PAYE, AIDS levy, NSSA, ZIMDEF), `reporting`, `bff`, `messaging` (email & WhatsApp), and `seed_demo`.
- **Scaffolded / in-flight detergent-brief modules** (`ffcfc84`, tracked in `memory-intelligence/implementation/requirements-2026-12-09.md`): `tenders`, `documents`, `commissions`, `performance`, `fleet`, `facilities`, `notifications`, `ai`, `website`, `payments`.
- **Active work packages (WP-A → WP-G):**
  - **WP-A:** Lots phase 2, partial fulfilment, unit-to-case packaging, shifts, manufacturing ledger, formula UI.
  - **WP-B:** Tenders, documents (tender vs general quote templates), commissions → payroll, performance reviews & daily activity report, fleet & facility logs.
  - **WP-C:** Critical alerts (`notifications`), WhatsApp reminders & interactive bot (formulas, staff, quick overviews), AI insights (`ai`), mobile POS PWA, new BFF dashboard KPIs.
  - **WP-D:** Data-driven roles (`identity`), CRM loss reasons / Google Calendar + ICS / email campaigns, Odoo `res.partner` CSV/XLSX import (`dataimport`).
  - **WP-E:** Multi-currency (USD functional, ZiG) & customer/vendor credit balances.
  - **WP-F:** E-commerce website (`website`) & Stripe / Apple Pay / Google Pay (`payments`).
  - **WP-G:** Detergent demo catalogue (replacing furniture), full oracle verification, browser walk-through.
- **ProjectFlow planning (Guide 28):** Stage 0 documentation (`MAIN.md`, `SPEC.md`, `features.json`, `tasks.json`) committed to `ChemgleeERP` (`a2a3dd1`), and **ChemgleeERP** project (`7b304e3b-92d1-42e7-83f9-accdc2367faf`) created in production workspace **RESTK SaaS** (`4b4091b8-e93e-468c-aee2-e62d08b326ac`) with all 17 ordered features and 23 feature-linked tasks loaded via `projectflow-mcp 0.2.1` (8 stage-gate milestones in `tasks.json` left for a workspace manager).

## Map
- `architecture/system-architecture.md` — modular monolith layering, BFF boundary, and enforcement (`import-linter`).
- `decisions/standing-decisions.md` — summary of accepted ADRs `0001`–`0021` (full texts live in `ChemgleeERP/memory-intelligence/decisions/`).
- In-repo specs & reviews:
  - `ChemgleeERP/SPEC.md` — user-flow feature specification and acceptance criteria.
  - `ChemgleeERP/docs/api/whatsapp-bot-contract.md` — Node.js WhatsApp interface ↔ Django BFF/messaging contract (v1, button-driven, HMAC-SHA256 signed).
  - `ChemgleeERP/memory-intelligence/implementation/requirements-2026-12-09.md` — detergent manufacturer discovery brief & WP ownership.
  - `ChemgleeERP/engineering-knowledge/reviews/2026-12-08-synthesis.md` — outside review panel findings & fix plan.

## Related
- Bug/issue logs & reports in `SOFTWARE-ENGINEER`: prefix `ChemgleeERP-`.
  - `reports/ChemgleeERP-2026-12-11-pr2-discovery-brief-code-review.md` — pre-merge code review of PR #2 against the Principal Engineer code-review guide.
  - `reports/ChemgleeERP-2026-12-11-frontend-ui-redesign.md` — PR #7 (`3e382c6`) frontend UI modernization (white light-mode default + opt-in dark mode, grouped collapsible sidebar, inline SVG module icons, `⌘K` Quick Jump, modernized shared UI primitives).
  - `reports/ChemgleeERP-2026-12-11-swiftpos-mobile-integration.md` — PR #8 direct SwiftPOS mobile terminal integration (`PosTerminal`, `/api/v1/pos/mobile/*`, `/pos/terminals` UI) and enterprise split login page redesign.
  - `reports/ChemgleeERP-2026-12-12-pr9-code-review-and-merge.md` — PR #9 code review, six bug fixes, and merge to `main`.
  - `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md` — PR #10 code review, four bug fixes, and manual merge after a CI billing block.
