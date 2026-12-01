# Mobile APK login fails for all users after download

**Date:** 2026-12-01
**Project:** LEC Virtual Labs (mobile_flutter)
**Environment:** Production
**Severity:** Critical
**Status:** Resolved

## Summary
Users downloading the Android app from the website's "Get Mobile App" button
could install and open it, but every login attempt failed. The published
APK was built without the production API URL baked in, so it shipped
pointing at `http://localhost:8000/api` — the Flutter dev default — which
resolves to nothing on a user's own phone.

## Symptoms
- Download completes fine (static file serve, no network dependency).
- App opens to the sign-in screen normally.
- Every sign-in attempt fails; reported by users as "can't log in after
  downloading the app."

## Environment Details
- **Server/Host:** client-side only — the APK itself, served statically at
  `/vlabs/downloads/lec-virtual-labs.apk` from `frontend/public/downloads/`.
- **Services Affected:** `mobile_flutter` Android release build.
- **Related Components:** `mobile_flutter/lib/core/auth/api_client.dart`,
  the download links in `frontend/src/features/auth/LoginPage.tsx` and
  `frontend/src/components/AppShell.tsx`.
- **Time First Observed:** reported 2026-12-01; APK file was built
  2026-11-25 (per commit `1117b03`, "add mobile/UI-UX parity components and
  web APK download button").

## Investigation Steps

### 1. Initial Diagnosis
Download and open both work (ruled out packaging/signing/corruption), so
the failure had to be in what the app does on first API call: login.

### 2. Root Cause Analysis
```bash
grep -n "baseUrl" mobile_flutter/lib/core/auth/api_client.dart
strings frontend/public/downloads/lec-virtual-labs.apk | grep -i localhost
```

### 3. Key Findings
- `ApiClient`'s `BaseOptions.baseUrl` falls back to
  `String.fromEnvironment('API_BASE_URL', defaultValue: 'http://localhost:8000/api')`
  — only overridable via `--dart-define` at build time.
- No script, CI config, or doc anywhere in the repo ever passes
  `API_BASE_URL`; the committed APK was built with a bare
  `flutter build apk --release`, so it baked in the dev default.
- Confirmed directly: `strings` on the shipped APK showed only the literal
  `http://localhost:8000/api`, nothing pointing at `hbca.tech`.

## Root Cause
The release APK build step never set `API_BASE_URL`, so the compiled app
shipped with the Flutter dev default (`localhost`), which is unreachable
from any device other than the machine it was built on.

## Prevention / Rule
**Guardrail:** a `scripts/build-mobile-apk.sh` wrapper (to be added) that
hard-codes `--dart-define=API_BASE_URL=https://hbca.tech/vlabs/api` and is
the only documented way to produce the distributable APK — `flutter build
apk` run bare must not be the path that produces the file served at
`frontend/public/downloads/`. Until that script exists, the deploy runbook
must call out setting `--dart-define=API_BASE_URL=...` explicitly whenever
the APK is rebuilt, and should include a one-line smoke check (`strings
app-release.apk | grep -c localhost` expected `0`) before a rebuilt APK is
copied into `frontend/public/downloads/`.

This closes the gap because the dev-default fallback itself is reasonable
(it's what makes local dev work without `--dart-define`); the actual bug
was a missing step in the *release* path, not in the fallback's existence.

## Solution

### Immediate Fix
```bash
cd mobile_flutter
flutter build apk --release --dart-define=API_BASE_URL=https://hbca.tech/vlabs/api
cp build/app/outputs/flutter-apk/app-release.apk ../frontend/public/downloads/lec-virtual-labs.apk
strings ../frontend/public/downloads/lec-virtual-labs.apk | grep -i "hbca.tech/vlabs/api\|localhost:8000"
# -> only hbca.tech/vlabs/api present, no localhost
```
Verified with `flutter test` (all 31 tests green) before replacing the
published file.

### Long-term Fix
Add the `scripts/build-mobile-apk.sh` wrapper described above and document
it in `mobile_flutter/README.md` and the deploy runbook, so no future
rebuild can omit `API_BASE_URL` again.

## Prevention
- [ ] Add `scripts/build-mobile-apk.sh` wrapper with the dart-define baked in
- [ ] Add the `strings | grep localhost` smoke check to the deploy runbook
- [ ] Document the build command in `mobile_flutter/README.md`
- [x] Configuration changes needed — none; this was a missing build flag,
  not a missing config value

## Related Issues
- None filed previously for this; flagged here as the first occurrence.

## References
- `mobile_flutter/lib/core/auth/api_client.dart`
- `intelligent_memory_management/architecture/deploy-runbook.md` (confirms
  production is `https://hbca.tech/vlabs`, API at `/vlabs/api/`)

---

**Resolved By:** tinomupezeni (with agent assistance)
**Time to Resolution:** same session
