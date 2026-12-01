# inDrive-Style Map Location Picker (Web)

**Date:** 2026-12-01
**Project:** MARITCHO
**Type:** Feature + Architecture Decision
**Status:** Completed (web); mobile deliberately out of scope, tracked

## Summary
Added a live map to MARITCHO's "Where is the job?" location sheet on web,
matching the user's ask for an inDrive-style experience: type a location,
see suggestions below, tap one to see it on a map, drag the pin to refine.
Built on free OpenStreetMap tiles (Leaflet) rather than Google Maps, per
explicit user confirmation and consistent with this project's prior ADR-012
decision to avoid live/billed geocoding APIs.

## Context / Trigger
User: "lets use maps such that when a user is entering their location a
suggestion is shown below and they click the locations they want, just like
how indrive does it." This is a direct continuation of the same-day
suburb-coverage work (ADR-012) and the "still saving as Entumbane" bug fix.

## Scope
**Included:** a new `LocationMap` component (Leaflet/react-leaflet, OSM
tiles), wired into the existing `LocationSheet` suburb combobox so picking
a suggestion recenters the map and tapping/dragging the pin confirms an
exact GPS location; the governing ADR; backlog entry; `FEATURES.md` update.

**Excluded, explicitly:** Google Maps (asked and declined by the user — see
Method); a Flutter/mobile equivalent (flagged `missing` in `FEATURES.md`
with a reason, not silently left to imply parity); any change to the
existing suburb suggestion/matching logic itself (reused as-is from the
same-day ADR-012/bug-fix work).

## Method
Before writing any code, asked the user to choose between free OpenStreetMap
tiles (Leaflet/flutter_map, no billing) and actual Google Maps (what inDrive
uses, but requires a Google Cloud project, billing, and an API key, which
would reverse ADR-012's reasoning) — this is exactly the kind of decision
this repo's global rule says to pause and verify rather than silently pick.
User chose free OpenStreetMap tiles.

Investigated `LocationSheet.tsx`'s existing combobox (already does "type,
see suggestions below, tap to select" via `matchSuburbs`/
`suburbMatchScore`) before building anything — the only genuinely new piece
needed was the map visualization and pin confirmation, not a new search UI.

Deliberately kept "map center" (a view hint, shown whenever a suburb is
picked) distinct from "confirmed GPS pin" (`JobLocation.latitude`/
`longitude`, `hasGpsPin`) to avoid silently upgrading a suburb-level pick
into a false claim of exact precision — this mirrors ADR-004's existing
distinction between suburb centroid and GPS pin. Verified this against the
existing (pre-this-session) `LocationSheet.test.tsx`, which asserts that
picking a suburb from the dropdown does *not* attach lat/lng — the first
implementation attempt violated this and was caught by that test, then
fixed by introducing the `previewCenter` prop instead of mutating the
confirmed pin.

## Decisions & Findings
- Confirmed via the existing, unmodified `LocationSheet.test.tsx` test
  ("supports picking a suburb from the dropdown list") that attaching a GPS
  pin automatically on suburb selection would have been a regression, not
  an improvement — caught before it shipped, not after.
- `next/dynamic(..., { ssr: false })` is needed since Leaflet touches
  `window` at import time; this is the first use of `next/dynamic` in this
  codebase.
- Default Leaflet marker icon resolution differs between Next's webpack
  (PNG import → `{ src }` object) and Vite/vitest (PNG import → plain
  string) — handled with a small `assetUrl()` helper rather than assuming
  one shape, since both environments needed to work (production build and
  the test suite).
- `react-leaflet`/Leaflet don't render reliably under jsdom (missing
  layout/canvas APIs) — mocked `LocationMap` at the module level in
  `LocationSheet.test.tsx` rather than fighting jsdom, since those tests
  cover suburb-selection logic, not map rendering.
- **Environment issue found, not caused by this work:** `node_modules/@img`
  and `node_modules/@types` are root-owned from an earlier `npm install`
  run as root in this dev sandbox, blocking a normal `npm install` for any
  new dependency. Worked around for this session only by manually
  extracting the exact published tarballs (`npm pack` + `tar -xzf
  --strip-components=1`) for `leaflet@1.9.4`, `react-leaflet@5.0.0`,
  `@react-leaflet/core@3.0.0`, and `@types/leaflet@1.9.23` directly into
  `node_modules`, and adding them to `package.json` normally.
  `package-lock.json` was deliberately **not** hand-edited or regenerated —
  that needs a real `npm install` once ownership is fixed, so the lockfile
  stays an honest, tool-generated record rather than something hand-faked.

## Changes Made
- `frontend/src/features/jobs/LocationMap.tsx` (new) — Leaflet map:
  `ClickToPick` (tap anywhere to set a pin), draggable `Marker`,
  `RecenterOnChange` (view follows either the confirmed pin or a suburb
  preview center), default-marker-icon asset handling for both Next and
  Vite bundling.
- `frontend/src/features/jobs/LocationSheet.tsx` — dynamic-imports
  `LocationMap` (`ssr: false`); added `previewCenter` (suburb centroid
  lookup via `mergeSuburbCoords`) and `handlePickOnMap` (reuses
  `findNearestSuburb`, same pattern as the existing GPS button).
- `frontend/src/features/jobs/LocationSheet.test.tsx` — mocks
  `LocationMap` to avoid jsdom/Leaflet incompatibility; all 5 existing
  tests pass unmodified in behavior.
- `frontend/src/styles/components.css` — `.location-map` container styling.
- `frontend/package.json` — added `leaflet`, `react-leaflet` (deps),
  `@types/leaflet` (devDep).
- `docs/architecture/adr/013-inDrive-style-map-location-picker.md` (new).
- `docs/backlog.md` — new `WEB-025` entry (`DONE`).
- `FEATURES.md` — new "Map-based location picker" row (web `done`, mobile
  `missing` with reason).

## Verification
- `npx tsc --noEmit` — clean (after resolving a type/asset-handling issue
  specific to the Vite vs. Next bundling difference).
- `npx next build` — full production build succeeds end-to-end (24/24
  static pages generated, TypeScript pass included).
- `npx vitest run` — 251/252 passing (same single pre-existing, unrelated
  `SignUpScreen` failure noted in the same-day suburb-coverage report;
  nothing newly broken).
- `npx eslint` / `npx prettier --check` — clean on all touched files.
- All verification above was run against the manually-extracted
  `node_modules` state described above, not a lockfile-reconciled
  `npm install` — see Follow-ups.

## Follow-ups / Deferred
- **Action needed, not optional:** once `node_modules` ownership is fixed
  (`sudo chown -R <user>:<user> frontend/node_modules`), run a real `npm
  install` in `frontend/` to reconcile `package-lock.json` against the
  `leaflet`/`react-leaflet`/`@types/leaflet` entries added to
  `package.json` this session. Nothing is broken today, but the lockfile is
  currently out of sync with the manually-populated `node_modules`.
- Mobile (Flutter) map equivalent (`flutter_map`, same free-OSM-tiles
  reasoning as this ADR) — not built this session, tracked in
  `FEATURES.md` as `missing` with a reason, not silently implied as parity.
- If MARITCHO's map traffic grows significantly, OpenStreetMap's public
  tile server (used directly here) has a usage policy that expects
  light/moderate load — revisit toward a paid-but-still-OSM-based tile
  provider (MapTiler, Stadia Maps, or self-hosted) before that becomes a
  problem, not preemptively (see ADR-013's Consequences).

## References
- `docs/architecture/adr/013-inDrive-style-map-location-picker.md`
- `docs/architecture/adr/012-nationwide-suburbs-from-geonames.md`
- `docs/architecture/adr/004-compound-geo-grounding.md`
- `reports/MARITCHO-2026-12-01-nationwide-suburb-coverage.md`

---

**Completed By:** tinomupezeni (with Claude)
**Duration:** Single session, 2026-12-01 (same day as the nationwide suburb
coverage and self-booking/suburb-fallback bug fixes).
