# "Use My Location" Buttons Never Touched GPS

**Date:** 2026-12-01
**Project:** MARITCHO
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
Found while building the Flutter map location picker (ADR-013, `APP-004`):
both of mobile's "use my location" affordances — `PostJobPage`'s "Use
current" (job location) and `WorkerSkillsPage`'s "Use my location" (worker
service area) — never actually read device location. Each just set the
suburb to `suburbs.first.name` (whichever suburb happened to come first
from the API) and showed a success toast implying it had worked.

## Symptoms
- Tapping "Use current"/"Use my location" always picked the same suburb
  (alphabetically/API-order first), regardless of where the device
  actually was, with a confirmation message ("Selected X" / "Set nearest
  suburb to X") that gave no indication anything was wrong.

## Environment Details
- **Server/Host:** N/A (mobile client-only bug)
- **Services Affected:**
  `mobile/lib/features/jobs/presentation/pages/post_job_page.dart`,
  `mobile/lib/features/workers/presentation/pages/worker_skills_page.dart`
- **Related Components:** job posting, worker service-area setup
- **Time First Observed:** found 2026-12-01 while building the Flutter
  equivalent of web's map location picker (ADR-013); not user-reported —
  surfaced by reading the existing code before replacing it.

## Investigation Steps

### 1. Initial Diagnosis
While wiring real GPS (`geolocator`) into the new Flutter location picker,
read the existing "Use my location" button handlers to understand what
they currently did, expecting to find a `Geolocator.getCurrentPosition()`
call to replace/reuse.

### 2. Root Cause Analysis
Neither handler called any location API at all:
```dart
onPressed: isSubmitting || suburbs.isEmpty
    ? null
    : () {
        setState(() => _suburb = suburbs.first.name);
        AppNotification.show(context, message: 'Selected ${suburbs.first.name}', ...);
      },
```
This looks like a placeholder that was meant to be wired to real geolocation
later and never was — the `Icons.my_location` icon and "Use my
location"/"Use current" label both strongly imply GPS, but the
implementation is pure UI-state (first item in whatever list loaded).

### 3. Key Findings
- Both occurrences are structurally identical, in two separate feature
  areas (`jobs` and `workers`) — same bug pattern, not two independent
  causes.
- Neither `geolocator` nor any location permission was declared in the
  project at all (`android/app/src/main/AndroidManifest.xml`,
  `ios/Runner/Info.plist`) before this fix — further evidence real GPS was
  never wired up, not just broken.
- A related, separate gap found at the same time: `JobsRepository.createJob`
  never accepted or sent `latitude`/`longitude` to
  `POST /jobs/request` at all — so even a correctly-wired GPS button
  wouldn't have persisted a precise pin, only the resolved suburb name.

## Root Cause
Placeholder UI left in place past the point where real geolocation should
have been wired in — nothing enforced that a button labeled/iconed for GPS
actually touches a location API, so it shipped looking functional while
doing nothing location-related.

## Prevention / Rule
**Guardrail:** none generic added — this was a one-off placeholder, not a
systemic gap. The practical guardrail is that `SuburbSearchField`/
`LocationPicker` (the new shared widgets both screens now use) are the only
sanctioned way to do suburb/location picking going forward; a future screen
needing this should reuse them rather than hand-rolling another "use my
location" button, which is exactly how this gap happened.

## Solution

### Immediate Fix
- Added `geolocator` dependency, Android (`ACCESS_COARSE_LOCATION`,
  `ACCESS_FINE_LOCATION`) and iOS (`NSLocationWhenInUseUsageDescription`)
  permission declarations.
- Replaced both fake handlers with real `Geolocator.checkPermission()` /
  `requestPermission()` / `getCurrentPosition()` calls, resolved to the
  nearest known suburb via `findNearestSuburb` (ported from web's
  `core/format/suburbs.ts` to `suburb_matching.dart`).
- Added `latitude`/`longitude` to `JobsRepository.createJob` and
  `PostJobCubit.submit` so the job-posting flow's GPS pin is actually sent
  to the backend (worker service areas don't carry a GPS pin — that field
  doesn't exist on `service_areas`, by design, so no equivalent change
  there).

### Long-term Fix
None needed beyond the above.

## Prevention
- [ ] Configuration changes needed — no
- [ ] Monitoring/alerts to add — no
- [x] Documentation to update — `FEATURES.md`/ADR-013 updated
- [x] Code changes required — done (see above)
- [x] Test coverage: `suburb_matching_test.dart` covers the ported matching/
      nearest-suburb logic (mirrors web's `suburbs.test.ts`); the GPS call
      itself isn't unit-tested (would need a `geolocator` mock/fake —
      judged lower value than the matching-logic tests given this is a
      thin wrapper around a well-tested third-party plugin).

## Related Issues
- `docs/architecture/adr/013-inDrive-style-map-location-picker.md`
- `reports/MARITCHO-2026-12-01-flutter-map-location-picker.md`

## References
- `mobile/lib/features/jobs/presentation/pages/post_job_page.dart`
- `mobile/lib/features/workers/presentation/pages/worker_skills_page.dart`
- `mobile/lib/features/suburbs/presentation/widgets/suburb_search_field.dart`

---

**Resolved By:** tinomupezeni (with Claude)
**Time to Resolution:** Found and fixed in the same session as the Flutter map rollout.
