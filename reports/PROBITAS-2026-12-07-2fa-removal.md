# 2FA removal from AgriCredit (ProbitasCo) sign-in

**Date:** 2026-12-07
**Project:** PROBITAS (AgriCredit)
**Type:** Architecture / Scope Decision (deviation from a documented requirement)
**Status:** Completed and deployed (`main` `7dbed1d`, live on `green` at `probitas.restk.tech`)

## Summary
Removed TOTP-based two-factor authentication from sign-in across the
backend and web frontend, leaving email + password as the sole sign-in
mechanism for all users including suppliers. This reverses a requirement
explicitly recorded in the project's own docs (`docs/open-questions.md`
OQ-12, sourced from the client brief's "two-factor for all back-office
users" mandate), at the user's explicit, twice-confirmed request.

## Context / Trigger
The user asked to "remove the 2FA authentication, the part on
authenticator code, and remain with email and password." Before touching
code, a check of the auth service (`apps/accounts/services/auth.py`'s
docstring) and `docs/open-questions.md` showed 2FA was not a default or
convenience feature here — it was a documented, brief-derived requirement
(OQ-12), extended by a prior project decision to also cover supplier
portal users. Removing it is therefore an override of a recorded decision,
not filling a silent spec. The user was asked to confirm twice: once on
the general security-posture tradeoff, once specifically on overriding the
documented OQ-12 requirement. Both were confirmed explicitly.

## Scope
**Included:** backend login flow and token issuance, OTP enrol/verify
endpoints and serializers, `MfaEnrolmentRequired` error, settings (django-
otp throttle/issuer config), frontend sign-in UI/hooks/API client,
regenerated OpenAPI schema + generated TS types, affected tests (backend
acceptance/regression, frontend Vitest + Playwright), demo scripts and
`demo.sh`/`demo.ps1`/`Makefile` `otp` subcommands, and the doc set
(`docs/open-questions.md`, `api-contract.md`, `architecture.md`,
`backend-config.md`, `frontend-config.md`, `file-structure.md`,
`prototype.md`, `request-flows.md`, `data-model.md`,
`agentic-engineering.md`).

**Excluded (deliberately):** dropping `django_otp`/`otp_totp` from
`INSTALLED_APPS` or migrating away the `otp_totp_totpdevice` table. That is
a separate, lower-risk cleanup (a DB migration, out of scope for a same-
session change under `database-change-safety` discipline) and isn't
required for the feature removal to be correct — the table is simply
unused going forward.

## Method
1. Located every OTP/MFA/TOTP touchpoint across backend and frontend with
   `grep` before editing anything, to size the actual blast radius.
2. Confirmed with the user before editing: once on the security
   trade-off, once specifically flagging that OQ-12 and the brief record
   this as a documented requirement, not a silent default.
3. Collapsed the backend login flow: `login()` now authenticates and
   returns tokens directly instead of raising `MfaEnrolmentRequired` /
   `MfaRequired` and waiting for separate enrol/verify calls. Kept
   `MfaJWTAuthentication`'s `mfa: true` claim check as-is (now an internal
   invariant satisfied by every token `issue_tokens()` produces) rather
   than renaming/removing it, to minimize blast radius on the token
   format and permission plumbing.
4. Updated the frontend to a single-step sign-in form and simplified
   `src/api/auth.ts`.
5. Regenerated the OpenAPI schema and frontend TS types locally
   (`python manage.py spectacular` + `openapi-typescript`), rather than
   hand-editing the generated `schema.d.ts`, per the repo's `make schema`
   convention.
6. Updated or removed every test exercising the old enrol/verify flow;
   added direct email+password coverage in its place.
7. Updated the demo tooling (`seed_demo.py`, `demo.sh`, `demo.ps1`,
   `Makefile`) and deleted `scripts/demo_otp.py`, whose entire purpose
   was gone.
8. Swept the doc set for every OTP/2FA/TOTP mention and updated each to
   match the new flow, rather than leaving stale docs that contradict the
   code.

## Decisions & Findings
- **The spec was not silent; this is an override, not an assumption.**
  Recorded explicitly in `docs/open-questions.md` OQ-12 as superseded,
  not just re-answered, so a future reader sees it was a deliberate
  reversal and can find the reasoning in
  `Project_Memory/PROBITAS/decisions/2026-12-07-2fa-removed.md`.
- **Kept the `mfa` JWT claim and `MfaJWTAuthentication` unchanged** rather
  than ripping them out, since every token is now issued through the same
  `issue_tokens()` path that always sets `mfa: true` — removing the claim
  entirely would have meant also touching `apps/core/context.py` and
  `apps/sync/views.py`, which reference device-registration checks that
  are unrelated to 2FA and out of scope here.
- **Left `django_otp`/`otp_totp` installed and the TOTPDevice table in
  place.** Removing an installed app and its migrations is a schema
  change that deserves its own review under this repo's
  `database-change-safety` discipline; it isn't required for correctness
  here since nothing reads or writes that table anymore.

## Changes Made
- Backend: `apps/accounts/services/auth.py`, `views.py`, `serializers.py`,
  `urls.py`, `apps/core/errors.py`, `apps/accounts/management/commands/create_admin.py`,
  `config/settings/base.py`, `config/settings/test.py`.
- Scripts: `backend/scripts/seed_demo.py` (TOTP seeding removed),
  `backend/scripts/demo_otp.py` deleted, `demo.sh`, `demo.ps1`, `Makefile`
  (`otp` targets removed).
- Frontend: `frontend/web/src/api/auth.ts`,
  `frontend/web/src/features/auth/hooks/useSignIn.ts`,
  `frontend/web/src/features/auth/SignInPage.tsx`,
  `frontend/web/src/features/auth/SignIn.test.tsx`,
  `frontend/web/src/app/App.test.tsx`, `frontend/web/e2e/prototype.spec.ts`.
- Generated: `frontend/shared/openapi.yaml`,
  `frontend/shared/api-types/schema.d.ts` (regenerated, not hand-edited).
- Tests: `backend/tests/acceptance/test_slice_00_foundation.py` (2FA test
  class replaced with a direct sign-in test),
  `backend/tests/regression/test_ecc_review_requests.py` (obsolete
  `TestEnrolment` class removed).
- Docs: `docs/open-questions.md`, `docs/api-contract.md`,
  `docs/architecture.md`, `docs/backend-config.md`,
  `docs/frontend-config.md`, `docs/file-structure.md`,
  `docs/prototype.md`, `docs/request-flows.md`, `docs/data-model.md`,
  `docs/agentic-engineering.md`.

## Verification
- `ruff check` on all touched backend files: clean.
- `python manage.py makemigrations --check`: no changes detected (confirms
  leaving `django_otp` installed needed no migration).
- Full backend `pytest` suite (started a local Postgres via
  `docker compose -f infra/compose/docker-compose.yml up -d db` since no
  stack was already running): **all tests passed**, including the
  rewritten sign-in acceptance test and the token-without-`mfa`-claim
  regression test.
- Full frontend `vitest` suite: **all 19 test files / 78 tests passed**,
  including the rewritten sign-in tests. `tsc --noEmit` and `eslint` on
  touched files: clean. Playwright e2e (`prototype.spec.ts`) was updated
  to match but not executed (needs the full demo stack up) — see
  follow-ups.
- `django-reviewer` and `security-reviewer` agents run on the full diff
  before commit: **no CRITICAL/HIGH findings** from either. Two MEDIUM
  documentation-quality notes from django-reviewer were addressed (added
  a clarifying comment to `MfaJWTAuthentication` in
  `apps/accounts/authentication.py` explaining the `mfa` claim is now a
  forgery guard, not an active 2FA gate).
- Committed to `main` (`7dbed1d`) and pushed to
  `restk-solutions/ProbitasCo`.
- **Deployed to production** (`hbca-vps`, blue→green, see
  `Project_Memory/PROBITAS/MAIN.md` "Current state" for exact mechanics):
  built images locally (push to `ghcr.io` failed as expected — registry
  still logged out on this host, a pre-existing known issue, not caused
  by this change), brought up `green`, confirmed `/auth/login/` returns
  `AUTHENTICATION_FAILED` directly with no OTP step, then cut over.
  Post-cutover check against `https://probitas.restk.tech` confirms the
  new flow is live. `blue` (`sha-7a385ea`, pre-removal) is untouched and
  is the rollback target.
- Found and handled 84 uncommitted tracked changes already sitting in the
  VPS working tree (unrelated to this change, pre-dating it) — stashed
  rather than overwritten; see `Project_Memory/PROBITAS/MAIN.md` for the
  stash message and recovery note.

## Follow-ups / Deferred
- Run Playwright e2e (`cd frontend/web && npm run e2e`, needs the demo
  stack) to confirm `prototype.spec.ts`'s updated sign-in flow end-to-end
  — not executed this session (Vitest was; e2e needs infra not spun up
  here).
- Decide whether to migrate away `django_otp`/`otp_totp` and drop
  `otp_totp_totpdevice` as a separate, reviewed cleanup.
- The 84-change stash left in the VPS checkout
  (`uncommitted-worktree-before-2fa-removal-sync-2026-12-07`) needs a
  human decision: recover and commit it, or confirm it's genuinely
  superseded by the already-merged PR #34/#38 work and safe to drop.
- `make verify`'s full target (lint, contracts, ledger guard, pip-audit,
  bandit) was not run as one invocation — its individual pieces
  (ruff, pytest, makemigrations --check) were run separately and passed;
  pip-audit/bandit specifically were not run this session.
- GHCR push still fails on `hbca-vps` (pre-existing, logged-out
  registry) — a future deploy or rollback that needs to *pull* rather
  than rebuild locally will hit this; re-authenticating `docker login
  ghcr.io` on the VPS is still outstanding (tracked in
  `Project_Memory/PROBITAS/MAIN.md` before this session too).

## References
- Decision: `Project_Memory/PROBITAS/decisions/2026-12-07-2fa-removed.md`
- `docs/open-questions.md` OQ-12 (ProbitasCo repo)

---

**Completed By:** Claude (Sonnet 5), session with tinotendamupezeni@thuthuka.tech
**Duration:** single session
