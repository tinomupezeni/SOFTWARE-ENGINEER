# Flutter inDrive-Style Map Location Picker (ADR-013 Mobile Parity)

**Date:** 2026-12-01
**Project:** MARITCHO
**Type:** Feature (web/mobile parity follow-up)
**Status:** Completed

## Summary
Built the Flutter equivalent of the web map location picker (ADR-013) added
earlier the same day: a searchable suburb field with suggestions, a live
OpenStreetMap-based map, and real GPS via `geolocator`. Along the way, found
and fixed a pre-existing bug — both "use my location" buttons on mobile were
non-functional placeholders — and a data-plumbing gap where mobile never
sent GPS coordinates to the backend at all.

## Context / Trigger
User: "ok, lets make the flutter update" — a direct follow-up to the
same-day web map feature (`WEB-025`), closing the parity gap `FEATURES.md`
had flagged (`missing` for mobile).

## Scope
**Included:** ported suburb fuzzy-matching logic to Dart
(`suburb_matching.dart`), a Flutter map widget (`flutter_map` + free OSM
tiles), a composite search+map picker (`LocationPicker`) for job posting, a
lighter search-only variant (`SuburbSearchField`) for worker service-area
setup, real GPS via `geolocator` (previously absent entirely), Android/iOS
location permission declarations, and `latitude`/`longitude` passthrough
from job posting to the backend (previously dropped on mobile).

**Excluded, deliberately:** drag-to-refine the placed pin (web has it,
`flutter_map`'s `Marker` has no built-in drag support — tap again to move
it instead); any change to worker service areas' data model (no GPS pin
there by design, only the suburb itself).

## Method
Read the existing `PostJobPage`/`WorkerSkillsPage` suburb-selection code
before changing anything, to understand what "Use my location" currently
did — this surfaced the fake-GPS-button bug (see Decisions & Findings)
before writing any new code, not after. Ported web's `suburbs.ts` matching
logic function-for-function to Dart (`suburb_matching.dart`) and verified it
against the same test cases as the web suite (`suburbs.test.ts`) ported to
`suburb_matching_test.dart`, so both platforms provably rank/resolve
suburbs identically rather than re-deriving the logic independently and
risking drift.

## Decisions & Findings
- **Found:** `PostJobPage`'s "Use current" and `WorkerSkillsPage`'s "Use my
  location" buttons never called any location API — both just set the
  suburb to `suburbs.first.name` and showed a success toast implying GPS
  had worked. Logged separately:
  `Mobile_Apps/MARITCHO-2026-12-01-fake-use-my-location-buttons.md`.
- **Found:** `JobsRepository.createJob` had no `latitude`/`longitude`
  parameters at all — mobile could never persist a GPS pin even before this
  session, unlike web (ADR-004). Fixed as part of this work since the new
  map pin would otherwise be silently discarded on submit.
- Extracted the suburb search+suggestions UI into its own widget
  (`SuburbSearchField`) rather than only building the job-location version,
  since the exact same "2,100-row list in a plain dropdown" usability
  problem existed in `WorkerSkillsPage` too (worth fixing for the same
  reason CORE-009's nationwide suburb expansion made it necessary on web).
- `flutter_map`'s `Marker` doesn't support drag like Leaflet's does;
  building a custom drag handler (manual `GestureDetector` + screen-to-
  LatLng projection) was judged out of proportion to this task's scope —
  tap-to-move is the documented, smaller alternative (`FEATURES.md`).

## Changes Made
- `mobile/lib/features/suburbs/domain/suburb_matching.dart` (new) — Dart
  port of `frontend/src/core/format/suburbs.ts`'s matching/nearest-suburb
  logic.
- `mobile/lib/features/suburbs/presentation/widgets/location_map.dart`
  (new) — `flutter_map` + OpenStreetMap tiles, tap-to-pick.
- `mobile/lib/features/suburbs/presentation/widgets/location_picker.dart`
  (new) — composite search field + map, used by `PostJobPage`.
- `mobile/lib/features/suburbs/presentation/widgets/suburb_search_field.dart`
  (new) — search-only variant (no map), used by `WorkerSkillsPage`.
- `mobile/lib/features/jobs/presentation/pages/post_job_page.dart` — real
  location picker replaces the dropdown + fake button.
- `mobile/lib/features/workers/presentation/pages/worker_skills_page.dart`
  — real suburb search replaces the dropdown + fake button.
- `mobile/lib/features/jobs/data/repositories/jobs_repository.dart`,
  `mobile/lib/features/jobs/presentation/cubit/post_job_cubit.dart` —
  `latitude`/`longitude` passthrough to `POST /jobs/request`.
- `mobile/android/app/src/main/AndroidManifest.xml`,
  `mobile/ios/Runner/Info.plist` — location permissions.
- `mobile/pubspec.yaml` — `flutter_map`, `latlong2`, `geolocator`.
- `mobile/test/features/suburbs/suburb_matching_test.dart` (new) — ported
  from web's `suburbs.test.ts`.
- `mobile/test/features/jobs/jobs_cubits_test.dart` — fake repository
  updated for `createJob`'s new parameters.
- `docs/architecture/adr/013-inDrive-style-map-location-picker.md` — status
  updated to both-platforms-done, consequences/related sections extended.
- `docs/backlog.md` — new `APP-004` entry (`DONE`).
- `FEATURES.md` — map-based location picker row updated to `done`/`done`
  with the remaining drag-to-refine gap noted.

## Verification
- `flutter analyze` — no issues (whole project, including the fake-
  repository fix needed in `jobs_cubits_test.dart` for the new
  `createJob` parameters).
- `dart format lib test` — formatted cleanly (5 files reformatted on save,
  no logic changes).
- `flutter test` — all 63 tests passed, including the 6 new
  `suburb_matching_test.dart` cases.
- No `flutter build` smoke test was run (not required by this project's own
  verification protocol, `AGENTS.md`'s "Verification Protocol" — `flutter
  analyze`, `dart format`, `flutter test` — which were followed in full).

## Follow-ups / Deferred
- Drag-to-refine the placed pin on mobile (web has it) — would need a
  custom `GestureDetector`-based marker drag implementation on top of
  `flutter_map`; not built this session, tracked in `FEATURES.md`.
- Same `node_modules`/lockfile caveat from the web session doesn't apply
  here (`flutter pub get` ran cleanly, no permission issues on mobile's
  tooling).

## References
- `docs/architecture/adr/013-inDrive-style-map-location-picker.md`
- `reports/MARITCHO-2026-12-01-indrive-style-map-location-picker.md` (web)
- `Mobile_Apps/MARITCHO-2026-12-01-fake-use-my-location-buttons.md`

---

**Completed By:** tinomupezeni (with Claude)
**Duration:** Single session, 2026-12-01 (same day as web map + nationwide
suburb coverage work).
