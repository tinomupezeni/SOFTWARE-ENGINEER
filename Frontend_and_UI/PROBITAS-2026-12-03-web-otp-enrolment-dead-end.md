# Web app MFA_ENROLMENT_REQUIRED flow dead-ended new accounts on sign-in

**Date:** 2026-12-03
**Project:** PROBITAS (AgriCredit)
**Environment:** Production (`probitas.restk.tech`)
**Severity:** High
**Status:** Resolved

## Summary
The React web app's sign-in flow treated `MFA_ENROLMENT_REQUIRED` as a terminal error message ("Ask an administrator"), even though no admin UI existed to enrol a user's TOTP device and the backend already exposed self-service enrolment endpoints (`/api/v1/auth/otp/enrol/` and `/api/v1/auth/otp/enrol/confirm/`). As a result, every newly created production account without a pre-seeded TOTP device — including freshly bootstrapped production admins — was permanently locked out of sign-in.

## Symptoms
- Attempting to sign in to `https://probitas.restk.tech` with a newly created admin account (`create_admin`) displayed a dead-end message telling the user to ask an administrator to enrol 2FA.
- No admin screen existed to enrol another user's TOTP device, leaving all new accounts unable to complete sign-in.

## Environment Details
- **Server/Host:** `hbca-vps` (`probitas.restk.tech`)
- **Services Affected:** Web frontend (`frontend/web/src/features/auth/` and `frontend/web/src/api/auth.ts`)
- **Related Components:** Backend auth endpoints `/api/v1/auth/login/`, `/api/v1/auth/otp/enrol/`, `/api/v1/auth/otp/enrol/confirm/`
- **Time First Observed:** 2026-12-03 (immediately after seeding first production admin accounts)

## Investigation Steps

### 1. Initial Diagnosis
Seeded the first real production admin accounts via the new `create_admin` management command (PR #35) and attempted to sign in on `probitas.restk.tech`.

### 2. Root Cause Analysis
Inspected `frontend/web/src/api/auth.ts`, `frontend/web/src/features/auth/hooks/useSignIn.ts`, and `frontend/web/src/features/auth/SignInPage.tsx` against `docs/api-contract.md` §2.

```bash
git show fdc78dd --stat
```

### 3. Key Findings
- Backend `/api/v1/auth/login/` returns `401` with error code `MFA_ENROLMENT_REQUIRED` and a signed `enrol_token` whenever a user has no confirmed TOTP device.
- Backend already implemented self-service enrolment via `POST /api/v1/auth/otp/enrol/` (returns `config_url` / TOTP secret) and `POST /api/v1/auth/otp/enrol/confirm/` (validates 6-digit code and returns JWT `access`/`refresh` tokens).
- The web client only handled `MFA_REQUIRED` and dropped `MFA_ENROLMENT_REQUIRED` into a dead-end message, which went unnoticed in local dev because `seed_demo.py` pre-created confirmed TOTP devices for demo accounts.

## Root Cause
Incomplete auth state-machine implementation in the web frontend (`frontend/web/src/features/auth/`), masked during development because dev seed accounts always had pre-confirmed TOTP devices and never exercised the `MFA_ENROLMENT_REQUIRED` branch.

## Prevention / Rule
**Guardrail:** Require an auth contract test (unit + E2E) that starts from a freshly created user with zero TOTP devices and asserts full sign-in completion through `MFA_ENROLMENT_REQUIRED` -> `/auth/otp/enrol/` -> `/auth/otp/enrol/confirm/` -> authenticated session.

Testing only against pre-seeded demo users with pre-confirmed TOTP devices hid an entire required auth state transition until production bootstrap; exercising a zero-device user in `SignIn.test.tsx` permanently catches regressions in the first-login enrolment path.

## Solution

### Immediate Fix
Implemented the missing self-service 2FA enrolment step in PR #37 (`fdc78dd`):
- `frontend/web/src/api/auth.ts`: handled `MFA_ENROLMENT_REQUIRED` returning `{ step: "enrol", enrol_token }`, and added `startEnrolment()` (`POST /auth/otp/enrol/`) and `confirmEnrolment()` (`POST /auth/otp/enrol/confirm/`).
- `frontend/web/src/features/auth/hooks/useSignIn.ts` and `SignInPage.tsx`: added the enrolment UI step that fetches and displays the authenticator secret/URI and confirms with a 6-digit TOTP code before issuing session tokens.
- `frontend/web/src/features/auth/SignIn.test.tsx`: added unit tests covering the enrolment flow.
- Merged via PR #37 -> `experimental` -> `main` (PR #38, `7a385ea`) and deployed to production (`blue` at `sha-7a385ea`).

### Long-term Fix
Keep the zero-device enrolment test in `SignIn.test.tsx` and verify the same self-service enrolment path exists on the React Native field app (`frontend/field`) if/when field users enrol on-device.

## Prevention
- [x] Code changes required (PR #37 merged and deployed to production at `sha-7a385ea`)
- [x] Unit test coverage added in `SignIn.test.tsx`
- [ ] Verify `frontend/field` (React Native) handles `MFA_ENROLMENT_REQUIRED` cleanly as well

## Related Issues
- `reports/PROBITAS-2026-12-03-pr34-experimental-merge-resolution.md`
- `Project_Memory/PROBITAS/MAIN.md`

## References
- PR #35: `backend/apps/accounts/management/commands/create_admin.py`
- PR #37 (`fdc78dd`): `fix(web): implement self-service 2FA enrolment on sign-in`
- PR #38 (`7a385ea`): `Merge pull request #38 from restk-solutions/experimental`

---

**Resolved By:** Claude / Antigravity
**Time to Resolution:** ~1 session (PR #37 + production deploy)
