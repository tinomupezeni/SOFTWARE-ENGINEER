# MARITCHO — Memory Index

**Last updated:** 2026-12-01
**Project repo:** /home/shadowe/Projects/MARITCHO (GitHub: Rest-creator/MARITCHO)
**One-line what-it-is:** An "inDrive-style" marketplace matching buyers who
post jobs (trade/skill, suburb, budget) to local workers who quote and get
booked — backend (Python, clean-architecture use cases) + Next.js web
frontend + Flutter mobile app.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
Maritcho connects buyers needing a job done (plumbing, electrical, etc.)
with workers for hire, matched by trade/skill and suburb. Buyers post a job
(trade, suburb/address/GPS, description, pricing mode — FIXED / NEGOTIABLE
/ AFTER_VISIT, photos), get matched to candidate workers, book one, track
the job through BOOKED → IN_PROGRESS → COMPLETED (or DISPUTED), and leave a
review. Non-standard constraints: offline-first (WhatsApp integration, PWA),
designed for inexpensive Android devices and small data bundles, and voice/
photo input preferred over complex forms. In worker-vs-buyer conflicts, the
project explicitly defaults to "design for the worker's worst day."

## Current state
- Backend: FastAPI-style clean-architecture app under `backend/app/apps/`
  (jobs, workers, accounts…), each split into `domain/` (entities, use
  cases, services), `infrastructure/` (SQLAlchemy models/repositories), and
  `interface_adapters/` (routers, schemas, dependencies).
- Frontend: Next.js app under `frontend/src/`, feature-folders under
  `features/` (jobs, employer, worker, accounts…), React Query for data
  fetching (`core/query/`), Playwright E2E + visual regression tests under
  `frontend/e2e/`.
- Mobile: Flutter app exists per AGENTS.md mobile architecture guidelines
  (feature-first `/features/feature_name/{data,domain,presentation}`,
  Cubit-based unidirectional data flow) — not yet explored in depth in this
  memory set.
- Deploy: `deploy/production/` with a `restk-vps` production target
  (recent commit "deploy: default to the restk-vps production target").
- **2026-11-24:** PR #14 ("support typing and GPS location in suburb
  options") reviewed — added `pricing_mode` (FIXED/NEGOTIABLE/AFTER_VISIT)
  and worker police-clearance vetting to the job/worker domain, plus GPS-pin
  location entry on the frontend.
- **2026-11-25:** PR #15 ("feat: shareable job links (WEB-024)") reviewed
  and merged to `main` — introduced public teaser links (`/j/[jobId]`,
  `GET /jobs/{job_id}/share`) that hide private buyer data (ADR-004),
  generated dynamic 1200x630 OpenGraph cards, defensive same-site redirection
  via `safeNextPath` (`?next=`), updated `openapi.yaml` contract spec, and
  added structured logging and typing cleanup.
- **2026-12-01:** Widened suburb coverage from the 6-suburb Bulawayo pilot
  to nationwide (~2,100 suburbs/towns), sourced offline from the GeoNames
  `ZW` populated-places dump rather than a live geocoding API (ADR-012,
  `CORE-009`). New `city`/`province` columns on `suburbs`; `/suburbs` gets
  its own higher limit cap (3000, up from the shared 200) plus `search`/
  `city` filters; web and mobile both updated to fetch the full set and
  cache it client-side, unchanged from the existing fetch-once-match-locally
  picker design. Also created the repo's `FEATURES.md` web/mobile parity
  ledger (didn't exist before) and fixed a stale "Bulawayo" display
  fallback found along the way. See `decisions/suburb-data-sourcing.md` and
  `reports/MARITCHO-2026-12-01-nationwide-suburb-coverage.md`.
- **2026-12-01 (same day, separate fixes):** Two user-reported bugs fixed.
  (1) Dual-role accounts (same person as buyer and worker) could offer on
  and book their own posted job — no check anywhere compared `worker_id` to
  `job.buyer_id`. Added `own_job_eligibility()` in `eligibility.py`, wired
  into every surface that lets a worker see/offer/book a job, plus filtered
  out of the open-jobs feed and search. See
  `Backend_and_API/MARITCHO-2026-12-01-dual-role-accounts-could-offer-on-and-book-own-jobs.md`.
  (2) Web's suburb write-in combobox silently saved unresolvable suburbs as
  an arbitrary fixed suburb ("Entumbane", from alphabetically-first-in-list)
  instead of asking the user to pick a real one. `resolveSuburbForJob` now
  returns `isKnownSuburb: boolean`; `PostJobScreen` blocks submission with a
  clear error when it's `false`. Mobile was never affected (strict
  dropdown, no write-in path). See
  `Frontend_and_UI/MARITCHO-2026-12-01-unresolved-suburb-write-ins-silently-saved-as-fixed-suburb.md`.
- **2026-12-01 (same day, follow-up feature):** Added an inDrive-style map
  to "Where is the job?" on web (`WEB-025`, ADR-013) — `LocationMap`
  (Leaflet + free OpenStreetMap tiles, no API key/billing, same reasoning
  as ADR-012's rejection of a live geocoding API). Picking a suburb
  suggestion recenters the map (preview only); tapping/dragging the pin
  sets the confirmed GPS pin via the existing `findNearestSuburb` reverse-
  lookup. Mobile has no equivalent yet (flagged `missing` in `FEATURES.md`
  with a note, not silently left looking like parity). **Resolved same
  day:** `frontend/node_modules/@img`/`@types` are still root-owned in this
  dev sandbox (never fixed), but `package-lock.json` was properly
  regenerated anyway, in an isolated temp directory with npm upgraded to
  v11 (the project's local npm, v9.2.0, hit an arborist bug —
  `Cannot read properties of null (reading 'edgesOut')` — resolving this
  dependency graph; v11 does not), then copied in and verified with a
  clean `npm ci`. The sandbox's own `node_modules` is still stale/manually
  patched and shouldn't be trusted for local dev in a future session until
  someone runs `sudo chown -R <user>:<user> frontend/node_modules && npm
  install` there — but the committed `package-lock.json` itself is now
  correct and is what production actually builds from. See
  `reports/MARITCHO-2026-12-01-indrive-style-map-location-picker.md`.
- **2026-12-01 (same day, mobile parity follow-up):** Built the Flutter
  equivalent of the above (`APP-004`) — `suburb_matching.dart` (Dart port of
  web's fuzzy matcher, test-verified against the same cases),
  `LocationMap`/`LocationPicker` (`flutter_map` + free OSM tiles) for job
  posting, `SuburbSearchField` (search-only, no map) for worker
  service-area setup. **Bugs found and fixed along the way:** both
  screens' "use my location" buttons were non-functional placeholders
  (picked `suburbs.first`, never touched GPS — see
  `Mobile_Apps/MARITCHO-2026-12-01-fake-use-my-location-buttons.md`); and
  mobile never sent `latitude`/`longitude` to `POST /jobs/request` at all
  (unlike web, ADR-004) — now does. Remaining gap: mobile's map pin isn't
  draggable like web's (`flutter_map` has no built-in marker drag) — tap
  again to move it; tracked in `FEATURES.md`, not silently implied as full
  parity. See
  `reports/MARITCHO-2026-12-01-flutter-map-location-picker.md`.
- **2026-12-01 (same day, deployed to production):** All of the above
  (nationwide suburbs, self-booking guard, suburb-fallback fix, web + the
  package-lock.json regeneration) shipped to production via
  `deploy/production/deploy.sh` — image tag `4f1530e1568a`, migration
  `f28b6c913d57` applied, pre-deploy backup taken automatically, all health
  checks (db, redis, api, pgvector, frontend) passed, public smoke check
  passed. Confirmed live: `GET /api/suburbs?city=Harare` returns real
  nationwide data. Mobile (Flutter) changes ship with the next app
  build/release, not this web/backend deploy. Noticed, unrelated to this
  deploy: a Postgres collation-version-mismatch warning on the production
  DB — flagged, not fixed, see
  `DevOps_and_Infrastructure/MARITCHO-2026-12-01-postgres-collation-version-mismatch.md`.

## Map
- `architecture/` — what the system looks like now (components, data flow,
  boundaries). Derivable from code in principle, kept here so an agent
  doesn't have to re-derive it every session.
- `decisions/` — **why** it's built this way, where "why" isn't visible
  from reading the code (alternatives considered, constraints, trade-offs
  accepted). Don't duplicate code-derivable facts here.
- `implementation/` — notes on specific non-obvious mechanisms (a tricky
  hook, an integration quirk) worth remembering without re-reading the
  code each time.
- `prompts/significant-tasks.md` — prompts that produced non-obvious
  architectural output worth reusing or referencing, not a log of every
  prompt.
- `change-history/` — dated entries, one per session/change that altered
  architecture or decisions. Not a diary of every commit — only entries
  that would otherwise force a re-read of git history to understand "how
  did we get here."

## Known gaps / don't trust this for
This memory set was created during a PR-review session (2026-11-24) that
only touched the `jobs`/`workers` domains and the job-posting frontend
flow. `architecture/`, `decisions/`, and `implementation/` are not yet
populated beyond this index — treat any architectural claim about areas
other than job posting/editing/pricing/location as unverified until a
future session fills them in. Flutter mobile app internals are untouched
here; see `AGENTS.md`'s "Mobile Architecture Guidelines" in the repo root
for the standing conventions instead.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `MARITCHO-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `MARITCHO-`.
