# ChemgleeERP — Memory Index

**Last updated:** 2026-12-12 (PR #9 Odoo comparison round 2, Chem-Glee brand UI & ZEST data merged to `main`)
**Project repo:** `/home/shadowe/Projects/ChemgleeERP` (`github.com/winstonjthinker/ChemgleeERP`)
**One-line what-it-is:** A clean-room Django modular-monolith + React/TypeScript ERP for a chemicals/detergent manufacturer replacing Odoo, with a single immutable general ledger, REA shadow reconciliation, and an independent accounting verification oracle.

> **Canonical in-repo memory:** This repo also maintains a rich in-repo memory at `/home/shadowe/Projects/ChemgleeERP/memory-intelligence/MAIN.md` (architecture docs, ADRs `0001`–`0021`, roadmap, and `requirements-2026-12-09.md`). Keep this central index synced with it.

## What this project is
ChemgleeERP replaces an Odoo 19 setup whose financial statements, provenance, payables/receivables, and analytics could not be trusted. Every operational module posts through one balanced, hash-chained `ledger` engine (`ledger.public.post_entry`), mirrored in a `rea` shadow ledger and checked by an independent double-entry oracle (`backend/verification/`) on both SQLite and PostgreSQL in CI.

## Current state
- **Branch state:** PR #9 (`experimental` → `main`, "Odoo comparison round 2, Chem-Glee brand UI and ZEST data", 17,398 additions/1,068 deletions) was reviewed pre-merge (`code-review` at `high`) and **merged to `main`** on 2026-12-12T09:45:15Z. The review found six real bugs (none architectural, so no deviation from ADRs and no PR comments were needed): a REA/payables desync on returns of zero-priced bill lines (purchasing), a missing ADR-0041 later-run guard on commission recompute, a Docker Compose healthcheck probing a stale database name, a stale bank-import preview letting Import stay enabled against unchecked inputs, a vendor-price modal carrying over stale form state, and (found only after push, via CI's dedicated `backend (postgres)` job) a cross-database Decimal-scale formatting bug in fleet cost reporting — verified against a real local `postgres:17-alpine` container before the final push. All six were fixed directly, each in its own commit, pushed immediately per the user's standing request for continuous visibility. Full detail: `reports/ChemgleeERP-2026-12-12-pr9-code-review-and-merge.md`.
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
