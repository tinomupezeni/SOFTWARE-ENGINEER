# Attendance (Verified Attendance Platform / "VerifiedHQ") — Memory Index

**Last updated:** 2026-12-13 (dashboard-wiring update)
**Project repo:** /home/shadowe/Projects/Attendance (github.com/tinomupezeni/VerifiedHQ)
**One-line what-it-is:** Cryptographically-verified workplace attendance platform for African enterprise environments (unreliable power/connectivity), using multi-signal sensor fusion (GPS geofence, Wi-Fi BSSID constellation, BLE beacon proximity, facial liveness, behavioral anomaly detection) instead of self-reported timekeeping.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
Replaces honor-system clock-in with evidence an employer/auditor can
actually trust. Three clients feed one event-sourced ledger: a Flutter
mobile app (BYOD check-in, kiosk QR mode), standalone HikVision fingerprint
terminals at fixed stations, and an admin dashboard for managers to
review/resolve flagged exceptions. Non-standard aspects: offline-first
(device monotonic clock reconciliation for power-cut resilience), and
attendance events are scored/classified (VERIFIED / PROBABLY_VERIFIED /
UNCERTAIN / REJECTED / SUSPICIOUS) rather than boolean present/absent.

## Current state
- **Backend** (`backend/`, FastAPI + PostgreSQL/PostGIS + Redis): mobile
  check-in pipeline (nonce → ECDSA signature verify → sensor fusion →
  ledger write) is implemented (Phase 1–3 per 2026-10-05 memory: anomaly
  detection, Wi-Fi BSSID constellation, BLE beacon services). As of
  2026-12-13, added a HikVision ISAPI ingestion adapter
  (`app/routers/hikvision.py`): `POST /hikvision/events` receives terminal
  pushes, `POST`/`GET /hikvision/terminals` registers/lists terminals. A
  terminal is modeled as an `employee_devices` row
  (`device_type='HIKVISION_TERMINAL'`, identified by IP/serial in the
  `public_key_spki` column instead of an actual key) rather than a schema
  change — see `docs/integrations/hikvision-fingerprint-terminals.md` in
  the project repo for the full integration contract.
- **Admin dashboard** (`admin/`): was a Laravel/Blade server-rendered app;
  **replaced wholesale on 2026-12-13** with a Lovable-built React 19 +
  TanStack Start frontend (from `github.com/tinomupezeni/screenshot-to-pixel-25`,
  squash-imported, no upstream git history kept). The old Laravel app's
  uncommitted edits at replace-time were preserved via `git stash`
  ("pre-replace: uncommitted Laravel admin edits") rather than deleted
  outright.
  **Wired to the live backend later the same session** (`admin/src/lib/api.ts`,
  `admin/src/hooks/use-attendance-api.ts`): Overview, Attendance/
  Exceptions, Employees, Worksites and the Reports worksite table now
  render real `/admin/ledger`, `/admin/workplaces`, `/admin/employees`
  data and real per-event evidence (`/exceptions/{id}`) when the backend
  is reachable, falling back to the original illustrative demo data
  (`demoAttendance`/`demoSites` in `data.ts`) otherwise — a "Live
  workspace"/"Demo workspace" indicator always shows which mode is active.
  The evidence dialog's manager decision now calls the real
  `POST /exceptions/{id}/override` for live records. Audit trail and
  Settings sections are still demo-only (no backend endpoint to back
  them). Requires `VITE_API_BASE_URL` (see `admin/.env.example`) and the
  backend's `ADMIN_DASHBOARD_ORIGINS` CORS env var to be set correctly —
  see `docs/integrations/hikvision-fingerprint-terminals.md` and
  `docker-compose.yml` for the dev defaults. Verified against a real
  Postgres/PostGIS+Redis+FastAPI stack this session (not just type-
  checked) — see
  `reports/Attendance-2026-12-13-admin-dashboard-live-wiring.md`.
- **Mobile** (`mobile/`): Flutter app, BYOD + kiosk modes — unexamined in
  detail this session. Note: its hardcoded backend base URL
  (`mobile/lib/services/api_service.dart`) uses host port **8010**, the
  same port docker-compose maps the backend to — this is the
  authoritative port; don't trust `:8000` in older docs (bug found/fixed
  2026-12-13, see `DevOps_and_Infrastructure/Attendance-2026-12-13-backend-port-mismatch-docs-vs-compose.md`).
- Known next step: Audit trail / Settings wiring once the backend grows
  the endpoints to back them; Wi-Fi/BLE anchor counts and an
  offline/reconciliation signal aren't exposed by any admin endpoint yet
  either (Worksites section shows "—" rather than fabricating them).

## Map
- `architecture/` — system/database/frontend shape (still the unfilled
  template — not yet backfilled beyond this MAIN.md).
- `decisions/` — why things are built this way (still the unfilled
  template).
- `implementation/` — non-obvious mechanics (still the unfilled template).
- `prompts/significant-tasks.md` — not yet populated.
- `change-history/` — not yet populated.

## Known gaps / don't trust this for
- This file was created 2026-12-13, backfilled only from what was learned
  incidentally while doing an admin-frontend swap + HikVision integration
  task — it has NOT been validated against the full codebase (sensor
  fusion internals, mobile app structure, Laravel-era admin business
  logic that may still need porting). Treat anything not explicitly
  sourced above as unverified.
- The pre-2026-12-13 Laravel admin app's business logic (device pairing
  UI, employee/workplace CRUD forms, ledger views) has no equivalent yet
  in the new React frontend — it's mock-data only. Don't assume feature
  parity.
- `architecture/`, `decisions/`, `implementation/`, `prompts/` files in
  this folder are still the unfilled template copies — their presence
  does not mean documentation exists; check each file's content before
  relying on it.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `Attendance-`. Note: some
  entries exist under a `VERIFIEDHQ-` prefix instead (2026-10-15/16) —
  same project, inconsistent prefix from earlier sessions.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `Attendance-`
  (and `VERIFIEDHQ-` for the same reason).
- `Attendance-2026-12-13-admin-frontend-swap-and-hikvision-ingestion.md`
  and `Attendance-2026-12-13-admin-dashboard-live-wiring.md` (this
  session's reports).
