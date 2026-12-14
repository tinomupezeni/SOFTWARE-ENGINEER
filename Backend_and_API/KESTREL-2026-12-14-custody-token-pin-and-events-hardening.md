# Kestrel Dispatch: Custody Token Bypass, Courier PIN Exposure & Missing Audit Events

**Date:** 2026-12-14
**Project:** KESTREL
**Environment:** Development (uncommitted working tree)
**Severity:** High
**Status:** Resolved

## Summary
The local server store (`src/lib/staff-store.server.ts`) that replaced Supabase RPCs in the uncommitted working tree introduced three custody-security regressions: public tracking bypassed `tracking_token` checks, courier shipment queries returned raw recipient handover `pin` and `tracking_token`, and milestone updates did not append timestamped audit records to `shipment.events`. Additionally, client auth exposed quick-fill demo credentials unconditionally and persistence relied on an ephemeral `.kestrel-data/kestrel-db.json` file.

## Symptoms
- Calling `trackShipmentBySeal(seal)` without a `tracking_token` returned non-demo private shipments.
- Calling `listShipmentsForStaff()` or `updateShipmentRun()` as a courier returned the recipient's 4-digit `pin` and secret `tracking_token`, allowing a courier to self-complete stage 4 without recipient verification.
- `shipment.events` remained empty `[]` across all milestone transitions, leaving the tracker timeline with static `"Confirmed"` labels instead of timestamps.
- `src/routes/auth.tsx` rendered hardcoded demo staff passwords in production builds.

## Environment Details
- **Server/Host:** Local TanStack Start + Vite 8 + Nitro
- **Services Affected:** `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`, `src/routes/auth.tsx`, `src/components/kestrel/tracker.tsx`
- **Related Components:** Standalone PostgreSQL + Drizzle (`src/db/schema.ts`, `src/db/index.ts`)
- **Time First Observed:** 2026-12-14

## Investigation Steps

### 1. Initial Diagnosis
Audited `src/lib/staff-store.server.ts` against `AGENTS.md` and `drizzle/migrations/0001_protect_recipient_pin.sql`.

### 2. Root Cause Analysis
- `trackShipmentBySeal` ended with `return found;` even when `token` was missing or mismatched.
- `listShipmentsForStaff` returned raw `Shipment` objects without a courier sanitizer.
- `updateShipmentRun` mutated `target.status` without appending to `target.events`.
- `src/routes/auth.tsx` lacked an `import.meta.env.DEV` guard around quick-fill demo credentials.

### 3. Key Findings
- Database-level RLS/RPC protections from `0000_kestrel_shipments.sql` and `0001_protect_recipient_pin.sql` were not replicated when moving to the TypeScript server store.

## Root Cause
Bypassing Supabase RPCs (`track_shipment`, `list_my_shipments`, `update_courier_run`) with a local JSON-backed TypeScript store dropped the security invariants previously enforced in SQL.

## Prevention / Rule
**Guardrail:** Enforce all custody invariants (constant-time `tracking_token` verification, `sanitizeShipmentForStaff()` courier redaction, ordered milestone transitions, and immutable `events` appends) in the server repository layer backed by automated unit tests (`src/lib/staff-store.test.ts`) that run in CI on every change.

Centralizing redaction and token checks in the repository layer with explicit negative unit tests ensures no endpoint or UI route can accidentally leak recipient PINs or bypass tracking tokens.

## Solution

### Immediate Fix
- Migrated `src/lib/staff-store.server.ts` to standalone **PostgreSQL + Drizzle ORM** (`src/db/schema.ts`, `src/db/index.ts`, `drizzle.config.ts`, `docker-compose.yml`, `.env.example`) with clean in-memory dev/test fallback when `DATABASE_URL` is unset.
- Enforced constant-time `tracking_token` verification in `trackShipmentBySeal()` for all non-demo shipments.
- Added `sanitizeShipmentForStaff()` to blank `pin` and `tracking_token` for couriers in both `listShipmentsForStaff()` and `updateShipmentRun()`.
- Recorded immutable `{ status, at, actor_id, lat, lng }` entries in `shipment.events` on creation and every milestone transition, and rendered Harare CAT timestamps in `src/components/kestrel/tracker.tsx`.
- Added 7-day expiring sessions, `secure` production cookies, env-configured bootstrap admin credentials (`KESTREL_ADMIN_EMAIL` / `KESTREL_ADMIN_PASSWORD`), and `import.meta.env.DEV` gating on quick-fill buttons in `src/routes/auth.tsx`.
- Added `src/lib/staff-store.test.ts` (4 negative/positive custody tests). Verified `bun run test` (3 files, 9 tests) and `bun run build` pass cleanly.

### Long-term Fix
Run `docker compose up -d && bun run db:push` for standalone Postgres environments and enforce `DATABASE_URL` + `KESTREL_ADMIN_PASSWORD` in production deployment config.

## Prevention
- [x] Unit tests added (`src/lib/staff-store.test.ts`)
- [x] Standalone Postgres + Drizzle schema created (`src/db/schema.ts`)
- [x] Roadmap & project memory updated

## Related Issues
- `reports/KESTREL-2026-12-14-caas-alignment-and-gap-plan.md`

## References
- `/home/shadowe/Projects/Kestrel Dispatch/src/lib/staff-store.server.ts`
- `/home/shadowe/Projects/Kestrel Dispatch/src/lib/staff-store.test.ts`
- `/home/shadowe/Projects/Kestrel Dispatch/src/db/schema.ts`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~10m
