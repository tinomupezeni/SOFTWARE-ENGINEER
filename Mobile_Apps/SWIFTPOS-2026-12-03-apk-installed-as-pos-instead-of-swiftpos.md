# SwiftPOS Android APK Installed Under Default Name "pos"

**Date:** 2026-12-03
**Project:** SWIFTPOS
**Environment:** Production (Android APK v1.0.0)
**Severity:** Medium
**Status:** Resolved

## Summary
The release Android APK installed on devices with the default Flutter scaffold label `pos` instead of `SwiftPOS` because `AndroidManifest.xml` still had `android:label="pos"` (and `main.dart` / Linux runner still used `QuickStore POS`).

## Symptoms
- Installing `swiftpos-latest.apk` on Android showed the app name as `pos` in the installer prompt and launcher drawer.

## Environment Details
- **Server/Host:** `restk-vps` (`https://swiftpos.restk.tech/downloads/swiftpos-latest.apk`)
- **Services Affected:** `mobile_app` (Android APK, Linux desktop title, MaterialApp title)
- **Related Components:**
  - `mobile_app/android/app/src/main/AndroidManifest.xml`
  - `mobile_app/lib/main.dart`
  - `mobile_app/linux/runner/my_application.cc`
- **Time First Observed:** 2026-12-03

## Investigation Steps

### 1. Initial Diagnosis
Grepped `mobile_app/` for platform display names (`android:label`, `title`, Linux GTK window title).

### 2. Root Cause Analysis
```bash
grep -rn "android:label\|QuickStore POS" mobile_app/android mobile_app/lib mobile_app/linux
```

### 3. Key Findings
- `mobile_app/android/app/src/main/AndroidManifest.xml:3` had `android:label="pos"`.
- `mobile_app/lib/main.dart:26` had `title: 'QuickStore POS'`.
- `mobile_app/linux/runner/my_application.cc:48,52` had `"QuickStore POS"`.

## Root Cause
Default Flutter project scaffold values (`pos` / `QuickStore POS`) were never updated to the final product name `SwiftPOS` before building the first release APK.

## Prevention / Rule
**Guardrail:** Run `aapt2 dump badging build/app/outputs/flutter-apk/app-release.apk | grep application-label` in the APK release checklist/CI step and assert `application-label:'SwiftPOS'`.

Verifying the compiled APK manifest metadata directly via `aapt2` catches stale scaffold labels or branding mismatches before the APK is published.

## Solution

### Immediate Fix
Updated `android:label="SwiftPOS"` in `AndroidManifest.xml`, `title: 'SwiftPOS'` in `main.dart`, and `"SwiftPOS"` in `my_application.cc`. Rebuilt the signed release APK, verified `application-label:'SwiftPOS'` via `aapt2 dump badging`, updated `website/src/routes/index.tsx` and `swiftpos-latest.apk.sha256` (`08c23cdb8a827917fe96e01419b4b0ede2c5a82554b1bbddf1c07ccf761535dc`), pushed commit `bcef516`, and redeployed `swiftpos-website` on `restk-vps`.

### Long-term Fix
Include `aapt2 dump badging` verification in the release build script.

## Prevention
- [x] Updated Android, Flutter `MaterialApp`, and Linux display names to `SwiftPOS`
- [x] Verified compiled APK `application-label:'SwiftPOS'` with `aapt2`
- [x] Rebuilt, uploaded, and redeployed `swiftpos-website` on `restk-vps`

## Related Issues
- `Mobile_Apps/SWIFTPOS-2026-12-03-apk-login-numpad-clipped-offscreen-on-phones.md`

## References
- `POS/mobile_app/android/app/src/main/AndroidManifest.xml`
- `POS/mobile_app/lib/main.dart`
- `POS/mobile_app/linux/runner/my_application.cc`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~8 minutes
