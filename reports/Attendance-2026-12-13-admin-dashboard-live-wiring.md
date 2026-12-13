# Wire the VerifiedHQ admin dashboard to the real FastAPI backend

**Date:** 2026-12-13
**Project:** Attendance (Verified Attendance Platform / VerifiedHQ)
**Type:** Feature
**Status:** Completed (core sections); several sections intentionally left demo-only

## Summary
The Lovable-built React admin dashboard (swapped in for the Laravel app
earlier this session — see
`Attendance-2026-12-13-admin-frontend-swap-and-hikvision-ingestion`
report) ran entirely on mock data. This session wired its Overview,
Attendance/Exceptions, Employees, Worksites and Reports sections to the
live FastAPI backend, with a graceful demo-data fallback when the backend
is unreachable, and verified the whole path end-to-end against a real
Postgres/PostGIS-backed backend instance, including a simulated HikVision
fingerprint punch flowing all the way to the ledger the dashboard reads.

## Context / Trigger
Direct user request: "wire the dashboard up to the real backend API,"
following the frontend swap and HikVision ingestion work from earlier in
the session. The user's underlying goal (stated in the prior turn) is
that physical HikVision fingerprint readers should produce punches
visible to management on this dashboard — this closes that loop.

## Scope
Included:
- A typed fetch client (`admin/src/lib/api.ts`) and React Query hooks
  (`admin/src/hooks/use-attendance-api.ts`) against the backend's existing
  `/admin/*`, `/exceptions/*` and `/hikvision/*` endpoints — no new backend
  endpoints were needed for this half of the work (the HikVision endpoints
  from earlier in the session already existed).
- `useWorkspaceData()`: combines `/admin/ledger` + `/admin/workplaces` into
  the dashboard's existing `Attendance`/`Site` shapes, with demo-data
  fallback while loading or on fetch failure, so the dashboard shell never
  renders blank.
- Live-wiring Overview, Attendance/Exceptions table, Employees directory,
  Worksites, and the worksite table in Reports.
- The evidence dialog (`review.tsx`) now fetches real per-event evidence
  (`GET /exceptions/{id}`) for live records, and the manager
  approve/reject/request-more-info decision now calls the real
  `POST /exceptions/{id}/override` endpoint, invalidating the ledger query
  on success.
- CORS middleware on the backend (`ADMIN_DASHBOARD_ORIGINS` env var),
  since the dashboard is a browser SPA calling the API cross-origin.
- `VITE_API_BASE_URL` wiring (docker-compose, `.env.example`).

Excluded (deliberately):
- Audit trail and Settings sections remain demo-only — there's no backend
  endpoint yet for a durable audit log read path (overrides exist, but a
  list/history endpoint doesn't), and Settings has nothing live to connect
  to (no organization/identity management endpoints exist).
- Wi-Fi/BLE anchor counts on the Worksites section are shown as "—" in
  live mode rather than fabricated — no admin endpoint exposes
  `workplace_anchors` counts.
- No authentication was added — the backend has none, so the dashboard
  calls it directly, same as the Laravel app it replaced did.

## Method
1. Read every existing frontend component (`data.ts`, `overview.tsx`,
   `sections.tsx`, `review.tsx`, `shell.tsx`) fully before changing
   anything, since the whole app is written as dense single-line JSX and
   a partial read risks missing a usage site.
2. Read the backend routers (`admin.py`, `exceptions.py`) to find the
   *existing* response shapes rather than inventing a new contract —
   the mapping functions in `data.ts` (`ledgerEventToAttendance`,
   `workplacesToSites`) are written directly against those shapes.
3. Kept the existing demo arrays (now `demoAttendance`/`demoSites`)
   rather than deleting them, per `admin/AGENTS.md`'s standing instruction
   to keep backend-agnostic demo data in `data.ts` — live and demo modes
   share the same `Attendance`/`Site` types so every component works
   unmodified in either mode.
4. Verified with the actual toolchain rather than by inspection alone:
   `tsc --noEmit` (clean), `bun run build` (clean, both client and SSR/
   nitro bundles), `bun run dev` serving a 200.
5. Stood up a real integration environment to prove the wiring, not just
   the frontend build: `docker compose -p attendance-smoketest up -d db
   redis`, ran the existing Alembic migration, ran the backend container
   on an alternate host port (to avoid colliding with another running
   project already on 8010 on this machine), registered an employee, a
   workplace and a HikVision terminal, POSTed a simulated fingerprint
   punch to `/hikvision/events`, and confirmed it appeared in
   `/admin/ledger` in exactly the shape the frontend's mapping code
   expects. Also verified the CORS preflight and actual GET succeed with
   an `Origin` header matching the dev server.
6. No connected browser was available in this environment
   (`claude-in-chrome` reported the extension not connected), so visual/
   DOM confirmation of the rendered dashboard was not possible — the
   verification above (type-check, build, API contract match, CORS) is
   the strongest evidence available without one.

## Decisions & Findings
- Found and fixed a pre-existing bug while picking a default API URL:
  `docker-compose.yml` maps the backend to host port 8010, matching the
  mobile app's hardcoded base URL, but the README and this session's
  earlier HikVision doc both said `:8000`. See
  `DevOps_and_Infrastructure/Attendance-2026-12-13-backend-port-mismatch-docs-vs-compose.md`.
- The ledger list endpoint (`/admin/ledger`) doesn't include the
  per-signal evidence breakdown — only `/exceptions/{id}` does. The
  Overview/Attendance table's signal bars for a live record therefore show
  the overall score repeated across all five signals until the evidence
  dialog is opened for that specific record, at which point real
  per-signal data (GPS mock-location flag, liveness confidence, device
  integrity flags) replaces it. This is noted inline in `data.ts`.
- "Offline sync" status has no backend equivalent currently (the ledger
  endpoint doesn't expose `reconstructed_event_timestamp` vs.
  `server_timestamp` divergence) — live mode always reports 0 offline
  check-ins rather than fabricating a number, pending a backend field to
  back it.

## Changes Made
- `admin/src/lib/api.ts` (new): typed fetch client.
- `admin/src/hooks/use-attendance-api.ts` (new): React Query hooks,
  including `useWorkspaceData()`.
- `admin/src/components/verified/data.ts`: demo arrays renamed/kept as
  fallback; added `ledgerEventToAttendance`, `workplacesToSites`,
  `presencePercent` mapping helpers and the `Site` type.
- `admin/src/components/verified/{overview,sections,review}.tsx`: live
  data wiring throughout, "Live workspace"/"Demo workspace" indicators,
  real evidence fetch + override mutation in the evidence dialog.
- `backend/app/main.py`: `CORSMiddleware` + `ADMIN_DASHBOARD_ORIGINS`.
- `docker-compose.yml`: `VITE_API_BASE_URL` for `admin`,
  `ADMIN_DASHBOARD_ORIGINS` for `backend`.
- `admin/.env.example` (new), `admin/.gitignore` (ignore `.env`).
- `README.md`, `docs/integrations/hikvision-fingerprint-terminals.md`:
  port-mismatch fix (see bug-log entry above).
- Commit: `449abc2`.

## Verification
- `tsc --noEmit`: clean.
- `bun run build`: clean (client + SSR + nitro bundles).
- `bun run dev`: serves 200.
- `bun run lint` (oxlint) could not run in this environment — the
  project's `oxlint.config.ts` requires Node ≥22.18.0's native TS config
  loading and errored despite Node 22.22.1 being installed (a tooling
  quirk unrelated to this change; not investigated further as it's
  pre-existing and out of scope).
- Full integration smoke test against real Postgres/PostGIS + Redis +
  FastAPI (see Method step 5) — confirmed a HikVision punch flows to
  `/admin/ledger` in the exact shape the dashboard consumes, and that
  CORS permits the dashboard's origin.
- Not verified: actual rendered DOM/visual output (no connected browser
  in this environment).

## Follow-ups / Deferred
- Wire Audit trail and Settings once the backend has a durable
  audit-history read endpoint and organization/identity endpoints,
  respectively.
- Expose `workplace_anchors` (Wi-Fi/BLE) counts via an admin endpoint so
  the Worksites section can show real numbers instead of "—".
- Expose offline/reconciliation status on the ledger endpoint so "Offline
  check-ins" can be a real metric in live mode.
- Get a connected browser (or ask the user to confirm visually) to close
  the verification gap noted above.
- The port-mismatch guardrail from the linked bug-log entry (single
  source for the backend's host port) is not yet implemented.

## References
- `Project_Memory/Attendance/MAIN.md` (updated this session)
- `DevOps_and_Infrastructure/Attendance-2026-12-13-backend-port-mismatch-docs-vs-compose.md`
- Prior report: `reports/Attendance-2026-12-13-admin-frontend-swap-and-hikvision-ingestion.md`
- Project repo commit: `449abc2`

---

**Completed By:** Claude Sonnet 5
**Duration:** Single session
