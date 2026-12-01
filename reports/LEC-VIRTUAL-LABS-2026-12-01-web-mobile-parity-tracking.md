# Web/mobile feature parity tracking set up

**Date:** 2026-12-01
**Project:** LEC Virtual Labs
**Type:** Process/Architecture Decision
**Status:** Completed

## Summary
After fixing a critical mobile login bug (see
`Mobile_Apps/LEC-VIRTUAL-LABS-2026-12-01-apk-login-fails-localhost-base-url.md`)
and finding that the web app's independent-student-signup feature (ADR-009)
had never been ported to the Flutter app, this session added a standing
mechanism so that gap doesn't recur silently: a global agent rule plus a
project-level feature-parity ledger.

## Context / Trigger
User asked, after the APK bug fix, to also port ADR-009 to mobile — then
asked more broadly: whenever a project has both web and mobile versions, any
agent (Claude Code, Codex, etc.) working on it should automatically carry a
web change over to mobile, and asked for thoughts on whether a feature-list
file per project would help track this.

## Scope
Included: a global rule in `~/.claude/CLAUDE.md` applying to any agent on
any project with paired web/mobile apps; a concrete parity ledger for this
project; porting ADR-009 to the Flutter client. Excluded: CI/automated
parity enforcement (discussed as a future option, not requested — see
Follow-ups) and retroactively auditing every other feature gap between web
and mobile beyond what the existing `screen_inventory.yaml` already tracked.

## Method
This project already had a working parity mechanism —
`mobile_flutter/planning/screen_inventory.yaml`, a screen/field-level
inventory with `built`/`partial`/`missing` status and notes, maintained by
the `migrate-web-to-flutter` skill. Rather than introduce a second,
competing tracking file, the new top-level `FEATURES.md` was designed to sit
above it: feature-granularity, pointing down into the existing file for
screen-level detail. The global rule names `FEATURES.md` as the convention
for *any* project, but the instruction for "no file yet" case says to create
one at whatever granularity the project needs — this project already had
the finer layer, so it got built on rather than duplicated.

## Decisions & Findings
- Confirmed via `strings` on the shipped APK that it had no production URL
  baked in at all — only `localhost:8000`, pointing to the specific Flutter
  `--dart-define` mechanism as the missing step (logged separately as a
  bug, not duplicated here).
- Confirmed, by reading `mobile_flutter/lib/features/auth/auth_completion_screens.dart`
  and `auth_controller.dart`/`api_client.dart`, that no client-side
  validation required a non-blank class code — so porting ADR-009 needed
  only a UI toggle, no API client change, matching how little the web side
  needed (ADR-009's own write-up: reused existing nullable `school`/
  `school_id` state, no new role).
- Chose "rule + ledger" (not rule alone, not rule + ledger + CI) per user's
  explicit choice when asked — rule alone relies entirely on an agent
  noticing drift from memory; a ledger makes current status an explicit,
  checkable artifact instead.

## Changes Made
- `~/.claude/CLAUDE.md`: new "Keep paired web/mobile apps feature-
  equivalent" section — applies to any agent, not just Claude Code.
- `/home/shadowe/Projects/Lec_virtual_labs/FEATURES.md`: new top-level
  parity table (14 feature rows), pointing to `screen_inventory.yaml` for
  detail.
- `mobile_flutter/planning/screen_inventory.yaml`: updated the
  `login-student` entry's note to record that independent sign-up is now
  ported.
- `mobile_flutter/lib/features/auth/auth_completion_screens.dart`: added a
  `noClassCode` toggle to `RegistrationScreen`, mirroring the web's
  `LoginPage.tsx` `noClassCode` state — hides the class-code field and
  sends `class_code: ""` to `registerStudent`.

## Verification
- `flutter analyze` on the changed file: no issues.
- `flutter test` (full suite, 31 tests): all passed.
- Manual read-through confirmed the backend contract (ADR-009) already
  accepts blank `class_code` with no required change on the client wiring
  layer.

## Follow-ups / Deferred
- CI-level parity enforcement (failing a build if `FEATURES.md` claims
  parity a merged web PR invalidates) was discussed with the user as a
  heavier option and explicitly not chosen this session — revisit if drift
  recurs despite the rule + ledger.
- `FEATURES.md` rows marked `partial`/`missing`/`unknown` (Practice,
  Student Intelligence AI, learning analytics, electronics labs-on-mobile)
  are pre-existing gaps, not newly introduced — not in scope to close here.
- No device-level (Android/iOS) manual QA of the new toggle was performed
  this session; only `flutter test`/`analyze` and code inspection.

## References
- `Mobile_Apps/LEC-VIRTUAL-LABS-2026-12-01-apk-login-fails-localhost-base-url.md`
- `intelligent_memory_management/decisions/ADR-009-independent-student-signup.md`
  (web-side decision this change ports)
- `mobile_flutter/planning/screen_inventory.yaml`

---

**Completed By:** tinomupezeni (with agent assistance)
**Duration:** same session
