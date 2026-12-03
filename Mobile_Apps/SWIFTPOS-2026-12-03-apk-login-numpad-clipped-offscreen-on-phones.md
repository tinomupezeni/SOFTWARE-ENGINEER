# SwiftPOS Android APK Login PIN Numpad Clipped Off-Screen on Phones

**Date:** 2026-12-03
**Project:** SWIFTPOS
**Environment:** Production (Android APK v1.0.0)
**Severity:** Critical
**Status:** Investigating

## Summary
On standard Android phones, the built SwiftPOS APK (`swiftpos-latest.apk`) renders `LoginScreen` using a hardcoded desktop/tablet `Row` layout (`Container(width: 840, height: 560)` with a fixed `width: 380` left operator panel and `Expanded` right PIN pad). On portrait phone viewports (360–430dp wide), the left panel consumes the entire screen width and clips the PIN numpad completely off-screen; on landscape phone viewports (360–390dp tall), the PIN pad overflows vertically by 86px, clipping the bottom row (`Clear / 0 / Backspace`). Users can tap the seeded operators (`Farai Moyo`, `Sarah Ncube`) to highlight them, but cannot enter a PIN or log in.

## Symptoms
- Installing and opening `swiftpos-latest.apk` on an Android phone displays only the purple "Select Operator" sidebar (`SwiftPOS / Zimbabwe Edition`, `Farai Moyo`, `Sarah Ncube`).
- Tapping operators toggles selection highlight and checkmark, so the app is alive and responsive, but no PIN numpad or login action is visible or reachable.
- Rotating to landscape reveals the numpad, but the bottom row (`0`, `Clear`, `Backspace`) overflows off the bottom edge of the screen.

## Environment Details
- **Server/Host:** Android mobile devices (APK served at `https://swiftpos.restk.tech/downloads/swiftpos-latest.apk`)
- **Services Affected:** `mobile_app` (Flutter Android client, v1.0.0+1)
- **Related Components:**
  - `mobile_app/lib/features/auth/login_screen.dart`
  - `mobile_app/lib/main.dart` (`PosScreen`, also has a hardcoded `width: 440` left pane in a `Row`)
  - `mobile_app/test/widget_test.dart` (only tested at `1280x800`)
- **Time First Observed:** 2026-12-03

## Investigation Steps

### 1. Initial Diagnosis
Checked three potential failure modes for Android APK login:
1. `sqflite` / `sqflite_common_ffi` initialization on Android (`pos_database.dart` only imports `sqflite_common_ffi`). Verified via `.dart_tool/flutter_build/dart_plugin_registrant.dart` and `sqflite_android-2.4.6` that `SqfliteAndroid.registerWith()` initializes `databaseFactory` on Android.
2. `PRAGMA journal_mode = WAL;` via `db.execute(...)` in `onOpen`. Verified in `sqflite_android-2.4.6/android/.../Database.java:514-535` that `execSQL` catches Android's PRAGMA row-return exception and retries via `rawQueryWithFactory`.
3. `LoginScreen` widget layout geometry on phone screen sizes.

### 2. Root Cause Analysis
Ran a Flutter widget test rendering `PosApp()` at standard phone portrait (`390x844`, DPR 1.0) and landscape (`844x390`, DPR 1.0) viewports and inspected rendered rects and layout errors:

```bash
cd /home/shadowe/Projects/POS/mobile_app && flutter test test/repro_mobile_login_test.dart
```

Observed output:
- **Portrait (`390x844`):**
  - `Sarah Ncube` rect: `Rect.fromLTRB(100.0, 412.8, 256.8, 432.8)` (visible and clickable)
  - PIN key `"1"` rect: `Rect.fromLTRB(455.9, 1446.5, 476.1, 1475.5)` (completely outside `390x844` viewport; `x > 390` and `y > 844`)
  - PIN key `"3"` rect: `Rect.fromLTRB(607.9, 1446.5, 628.1, 1475.5)` (off-screen)
- **Landscape (`844x390`):**
  - PIN key `"0"` rect: `Rect.fromLTRB(601.9, 399.5, 622.1, 428.5)` (clipped below bottom edge `390`)
  - `A RenderFlex overflowed by 86 pixels on the bottom.`

### 3. Key Findings
- `LoginScreen` (`login_screen.dart:99-118`) hardcodes `Container(width: 840, height: 560, clipBehavior: Clip.antiAlias)` containing a `Row` with a fixed `Container(width: 380)` on the left and an `Expanded` panel with `Padding(horizontal: 48, vertical: 36)` and a `SizedBox(width: 280)` numpad on the right (requiring >= 756dp width and >= 430dp height).
- On phones in portrait, `Container(width: 840)` clamps to viewport width (~360–430dp), the `380dp` left panel takes almost the entire width, `Expanded` gets 0–50dp minus 96dp horizontal padding, text wraps 1 char/line vertically, and `clipBehavior: Clip.antiAlias` silently clips the entire PIN pad off-screen.
- `PosScreen` (`main.dart:302-318`) has the same desktop-only layout bug: a `Row` with a fixed `SizedBox(width: 440)` left register deck and an `Expanded` right product catalog grid, which leaves 0px for the product catalog on portrait phones even after login.
- Existing `widget_test.dart` hardcoded `tester.view.physicalSize = const Size(1280, 800)` and never tapped PIN keys, so phone viewport breakage went undetected.

## Root Cause
`LoginScreen` (and `PosScreen`) were built exclusively for wide landscape tablet/desktop viewports using fixed-width side-by-side `Row` containers (`380dp` and `440dp`) with no `LayoutBuilder` responsive breakpoint and no `SingleChildScrollView` fallback, causing the PIN numpad on `LoginScreen` to be clipped completely off-screen on Android phones.

## Prevention / Rule
**Guardrail:** Add a mandatory Flutter widget test suite that renders every top-level screen (`LoginScreen`, `PosScreen`, `ManagerPortalScreen`) across both phone portrait (`390x844`), phone landscape (`844x390`), and tablet (`1280x800`) viewports, asserting zero `FlutterError` layout overflows and verifying interactive hit-test completion (entering a PIN and logging in, adding a product to cart).

Testing only at `1280x800` masked a total usability blocker on Android phones; enforcing multi-viewport overflow + hit-test assertions in `flutter test` guarantees narrow-screen regressions fail before an APK is built.

## Solution

### Immediate Fix
Pending user approval to implement responsive layouts for `LoginScreen` (and `PosScreen` / `ManagerPortalScreen`), add multi-viewport login/checkout widget tests, rebuild `swiftpos-latest.apk`, and redeploy the website APK download.

### Long-term Fix
1. Make `LoginScreen` responsive via `LayoutBuilder`: stack Operator Selector and PIN Numpad vertically inside a `SafeArea` + `SingleChildScrollView` when `maxWidth < 760` (compact mobile), and keep the side-by-side card on wide screens (with scroll protection when height < 560).
2. Make `PosScreen` responsive for narrow viewports (e.g. tabbed/bottom-sheet Cart vs Catalog switch on `< 840dp` widths) so users can actually sell on phones after logging in.
3. Audit `ManagerPortalScreen` and modal dialogs (`width: 520`, `480`, `440`, `400`) to use `ConstrainedBox(maxWidth: ...)` instead of fixed `width`.

## Prevention
- [ ] Add responsive breakpoints to `LoginScreen`, `PosScreen`, and `ManagerPortalScreen`
- [ ] Add phone portrait (`390x844`) + phone landscape (`844x390`) + tablet (`1280x800`) widget tests covering full PIN login
- [ ] Rebuild and re-sign `swiftpos-latest.apk` and update SHA-256 on the landing page

## Related Issues
- None

## References
- `POS/mobile_app/lib/features/auth/login_screen.dart`
- `POS/mobile_app/lib/main.dart`
- `POS/mobile_app/test/widget_test.dart`

---

**Resolved By:** Antigravity (Investigation complete; fix pending approval)
**Time to Resolution:** Investigation ~5 minutes
