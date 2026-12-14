# Kestrel Dispatch: Competitive Research Alignment & Phased CaaS Gap-Closure Plan

**Date:** 2026-12-14
**Project:** KESTREL
**Type:** Scope Decision / Architecture & Product Planning
**Status:** Completed

## Summary
Audited the Kestrel Dispatch TanStack Start codebase against December 2026 Harare competitive intelligence, saved the research to `research.md`, realigned `prd.md` and `roadmap.md` around Compliance-as-a-Service (CaaS) infrastructure and a Managed Principal Reseller Phase 2 model (replacing P2P fare bidding), and produced a phased gap-closure implementation plan (`Phase 1A` through `Phase 2`).

## Context / Trigger
User requested a full review of the Kestrel Dispatch system followed by an assessment against Harare B2B courier competitive intelligence, asking to align project documentation and produce a phased plan to close critical gaps and make Kestrel defensible.

## Scope
- **Included:** Full read-through of Kestrel Dispatch codebase, tests (`bun run test`), and uncommitted working tree; creation of `research.md`; rewrite of `prd.md` and `roadmap.md`; phased implementation plan covering security/persistence hardening, CaaS core, ZIMRA FDMS billing, fleet ops, POTRAZ governance, and Phase 2 hybrid marketplace.
- **Excluded:** Application code changes and database migrations (awaiting user approval on persistence strategy — Option A Supabase/Lovable vs. Option B standalone Postgres — before executing Phase 1A).

## Method
1. Inspected project structure, `package.json`, `AGENTS.md`, `drizzle/migrations/`, `src/lib/*`, `src/components/kestrel/*`, and `git status` / `git log`.
2. Verified baseline test health via `bun run test` (2 files, 5 tests passing).
3. Mapped every implemented capability and uncommitted change against the six-tier Harare competitive landscape and 2025–2026 Zimbabwe statutory shifts (ZIMRA FDMS 15.5% VAT, POTRAZ SI 110/2023 + SI 155/2024 + SI 101/2026, MCAZ GL-06/08/22, SI 76 title deeds).

## Decisions & Findings
- **Baseline parity only:** Current app covers live GPS + OSRM routing, 4-digit PIN, Harare zone presets, and WhatsApp links — all commoditized by POST Bike (ZIMPUDO), DhudhuGo, ZimQuote, and LyniaGo.
- **Uncommitted working-tree regressions identified (Phase 1A blockers):**
  - `src/lib/staff-store.server.ts` replaced Supabase calls with an ephemeral `.kestrel-data/kestrel-db.json` file store.
  - `trackShipmentBySeal()` bypasses `tracking_token` checks on non-demo shipments (violating `AGENTS.md`).
  - `listShipmentsForStaff()` exposes `pin` and `tracking_token` to couriers (regressing `0001_protect_recipient_pin.sql`).
  - `updateShipmentRun()` increments `status` without appending timestamped entries to `events`.
- **Strategic pivot:** Replaced Phase 2's "inDrive for Couriers" P2P fare bidding in `prd.md` with a **Managed Principal Reseller** model onboarding vetted Tier 4 VAT-registered Harare SME fleets to avoid the Sendy VAT + 4% POTRAZ principal-reclassification trap and off-platform disintermediation.

## Changes Made
- Created `/home/shadowe/Projects/Kestrel Dispatch/research.md`
- Updated `/home/shadowe/Projects/Kestrel Dispatch/prd.md`
- Updated `/home/shadowe/Projects/Kestrel Dispatch/roadmap.md`
- Created phased implementation plan artifact (`implementation_plan.md`)
- Updated `Project_Memory/KESTREL/MAIN.md` and added `Project_Memory/KESTREL/decisions/caas-positioning-and-phase2-pivot.md`

## Verification
- Verified `bun run test` passes (2 test files, 5 tests).
- Verified all updated docs are internally consistent across `research.md`, `prd.md`, `roadmap.md`, and `implementation_plan.md`.

## Follow-ups / Deferred
- User to choose persistence path (Option A: Supabase + Lovable migrations vs. Option B: standalone Postgres/Drizzle) and approve the phased plan before executing Phase 1A hardening.

## References
- `/home/shadowe/Projects/Kestrel Dispatch/research.md`
- `/home/shadowe/Projects/Kestrel Dispatch/prd.md`
- `/home/shadowe/Projects/Kestrel Dispatch/roadmap.md`
- `Project_Memory/KESTREL/MAIN.md`
- `Project_Memory/KESTREL/decisions/caas-positioning-and-phase2-pivot.md`

---

**Completed By:** Antigravity
**Duration:** ~10m
