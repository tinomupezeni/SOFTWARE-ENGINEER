# PROBITAS (AgriCredit) — Memory Index

**Last updated:** 2026-12-07
**Project repo:** /home/shadowe/Projects/ProbitasCo (GitHub: `restk-solutions/ProbitasCo`)
**One-line what-it-is:** Agricultural input distribution + farmer credit platform for Tongaat sugarcane growers. Django+DRF+Celery+Postgres backend, React+Vite web frontend, React Native field app (offline).

Read this file first, every session, before touching the codebase. If
something here is stale or wrong, fix it in the same session you notice.

## What this project is
Monorepo: `/backend` (Django+DRF+Celery+Postgres), `/frontend/web`
(React+Vite), `/frontend/field` (React Native, offline), `/infra`, `/docs`.
Business logic lives only in `apps/*/services/`; ledger/event tables are
insert-only (reverse-and-replace, never UPDATE/DELETE); money is always
Decimal+currency. See the project's own `CLAUDE.md` for the full
non-negotiable architecture rules — don't duplicate them here.

## Current state
- **App:** Slices 23-28 (supplier portal, grower registration, credit
  applications, agreements/stock, recovery files, audit trail, disputes)
  merged via PR #34 into `experimental`, then `experimental` -> `main`
  via PR #38 (`7a385ea`, 2026-12-03). Also includes `create_admin`
  management command (PR #35).
- **2FA REMOVED from sign-in — DEPLOYED to production (2026-12-07,
  `7dbed1d`, green):** at the user's explicit request, overriding the
  documented brief requirement recorded in `docs/open-questions.md`
  OQ-12. Sign-in is now email + password only for every user including
  suppliers; the self-service TOTP enrolment from PR #37 (`fdc78dd`) is
  gone. `django_otp`/`otp_totp` stay installed; `otp_totp_totpdevice` is
  untouched (existing TOTP devices just go unused). Reviewed by
  django-reviewer + security-reviewer (no CRITICAL/HIGH), full backend
  pytest + full frontend vitest pass. See
  `decisions/2026-12-07-2fa-removed.md` and
  `SOFTWARE-ENGINEER/reports/PROBITAS-2026-12-07-2fa-removal.md`.
  - **Deploy mechanics (manual, since CI/CD is still broken — see
    below):** VPS working tree at `/sdb-disk/projects/probitas` had **84
    uncommitted tracked changes** sitting on stale commit `d25cf4b`
    (2026-11-23, older than the deployed `sha-7a385ea`) — stashed there
    (`git stash`, message `uncommitted-worktree-before-2fa-removal-sync-
    2026-12-07`, not dropped) rather than discarded; recover with
    `git stash pop` in that checkout if that in-progress work is still
    wanted. Untracked files there (new BFF screens: applications,
    agreements, portal, audit, disputes; slice 23-28 test files) were
    left alone — they match work already merged via PR #34/#38, so
    almost certainly stale duplicates, not unique.
  - Deployed via `git archive HEAD | tar -x` locally → `rsync --delete`
    into the VPS checkout (excluding `.env.production`, `active_color`,
    `.sha_blue`, `.sha_green`, `data/`, `.git/`) → built backend+frontend
    images locally on the VPS (`ops/deploy/deploy-color.sh green
    7dbed1d`, which fails at the `docker push` step as expected — ghcr.io
    is still logged out there, see below — but the local build/tag
    completes first) → manually ran the remaining steps from that script
    (bring up `db`/`redis` singletons, bring up the `green` app tier,
    poll health) → verified `green`'s `/auth/login/` directly returns
    `AUTHENTICATION_FAILED` with no OTP step → `ops/deploy/cutover.sh`.
  - **Rollback target:** `blue` at `sha-7a385ea` (pre-removal, with
    TOTP) is untouched and still running — `ops/deploy/cutover.sh` with
    no argument flips straight back to it if this needs reverting.
  - Existing users in production who already enrolled a TOTP device keep
    working fine (sign-in just no longer asks for the code); nothing
    about their accounts needs migrating.
- **Production (`probitas.restk.tech` on `hbca-vps`):** LIVE. Blue/green
  stack runs at `/sdb-disk/projects/probitas/` sharing the `hbec-gateway`
  Caddy reverse proxy (`hbec_edge-net`).
  - Active color: `blue` at `sha-7a385ea` (deployed & cut over 2026-12-03).
  - Passive/rollback color: `green` at `sha-ac7f58b` (untouched; run
    `ops/deploy/cutover.sh` to roll back).
  - Singletons: `agricredit-db` (postgres:16-alpine) and `agricredit-redis`
    (redis:7-alpine) under compose project `agricredit-data`, data bound to
    `/sdb-disk/projects/probitas/data/{postgres,redis}`.
  - Production admin accounts seeded (`tinotendamupezeni@thuthuka.tech` and
    `admin@probitasco.com`; latter has a weak initial password that should
    be rotated). Both self-enrol TOTP on first login.
- **CI/CD (KNOWN BROKEN):** GitHub Actions is broken for
  `restk-solutions/ProbitasCo` since the org transfer — `deploy.yml` hits
  `startup_failure` before any job starts, and `ci.yml` has not triggered
  since 2026-11-23. Requires org-admin investigation (likely Actions/billing
  setting). Until fixed, deploys are manual via SSH: sync `main` to
  `/sdb-disk/projects/probitas/` (preserving `.env.production`,
  `active_color`, `.sha_*`, `data/`, `.git/`), build images locally on
  `hbca-vps`, bring up the passive color, verify health/migrations/bundle,
  and run `ops/deploy/cutover.sh`.
- **Docker registry auth on `hbca-vps`:** Logged out of `ghcr.io`
  (`~/.docker/config.json` has `{"auths": {}}`) after stale credentials broke
  even public pulls. Consequently `docker push` in `deploy-color.sh` will
  fail until re-authenticated; manual deploys build and run images locally.
- **Health endpoint:** `GET /api/v1/health/` (`apps/core/views.py::HealthView`)
  checks DB only (`SELECT 1`), does not check Redis or Celery.
- **Celery Beat gap:** Worker runs queues
  `default,imports,integrations,notifications`, and `CELERY_BEAT_SCHEDULE`
  defines a 5-min Zoho retry-due postings task, but **no Celery Beat
  process runs anywhere** (dev or prod).
- **Open low-priority nits from PR #34 review:**
  1. Approvals inbox currency-budget display mismatch (needs design decision).
  2. New BFF endpoints from Slices 23-28 not yet documented in
     `docs/api-contract.md`.

## Map
- `architecture/` — not yet populated beyond what's in this file; the
  project's own `docs/data-model.md`, `docs/request-flows.md`,
  `docs/api-contract.md` are the real architecture source of truth and
  should be read directly rather than mirrored here.
- `decisions/2026-12-07-2fa-removed.md` — 2FA removal, overriding OQ-12.
- `implementation/` — not yet populated.
- `prompts/significant-tasks.md` — not yet populated.
- `change-history/2026-11-23-deploy-pipeline.md` — the deploy pipeline
  addition described above.

## Known gaps / don't trust this for
This memory folder was created in the same session as the deploy pipeline
work and has not yet been filled in from a full read of the application
code (business logic, data model, request flows) — only from what that
session touched (deploy/infra, settings, health endpoint, Celery config,
frontend build). Treat the "Current state" section above as accurate for
deploy/ops topics and verify against code/docs for anything else.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `PROBITAS-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `PROBITAS-`.
