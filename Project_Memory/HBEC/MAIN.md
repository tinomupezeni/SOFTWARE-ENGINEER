# HBEC — Memory Index

**Last updated:** 2026-12-24
**Project repo:** /home/shadowe/Projects/HBEC (git; `master` deploys, `experimental` is the working tip)
**One-line what-it-is:** HBCA's education platform — student learning app, platform-admin panel, per-school portal, payments and AI-exam harness — as a multi-service monorepo deployed blue/green to one VPS.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built
the way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
HBEC serves Zimbabwean schools: students study and sit exams
(`STUDENT/`), platform staff operate the whole catalogue
(`ADMIN/`), schools run their own rosters and imports
(`SCHOOLS/`), with supporting services for notifications, payments,
AI generation (`AGENTIC_HARNESS/`), code execution and video. It is
non-standard in two ways that shape everything else: **blue/green
deployment of 10+ services behind one Caddy gateway on a single VPS
(`hbca-vps`)**, and **service-to-service calls are HMAC-signed
(`ServiceSignature` v2, one copied module per service, golden vectors in
`contracts/service-signature/`)** rather than being trusted by network
position.

- **2026-11-23:** PRs #168–#175 (see line below) merged into `experimental` after review; `experimental` tip is now `cd70a053e`. Three merges (#171, #172, #173) required hand-resolving a JSON merge conflict in `contracts/question-diagrams/fixtures.json` (multiple PRs appending fixtures at the same point) — verified by parsing the resolved file and checking for duplicate names each time. None of this is on `master` yet (a separate, later promotion decision) and none of it is CI-verified (Actions still blocked). See `reports/HBEC-2026-11-23-pr-168-to-175-merged-to-experimental.md`.
## Current state
- **2026-12-24:** Open PRs #187 (release to `master`), #179 (same code to `main`) and #176 (draft) reviewed. The first pass wrongly found no bugs; a second found three, fixed in PR #188. #188 and then #187 were **merged to `master` the same day (`df4069357`), not deployed**; #179 and #176 are still open. The bugs: marking ignored signs and operators, ZB defaulted to its sandbox, and Payments was not given `REPLICATION_HMAC_KEY`. Before deploying, `.env` needs that key and Admin's payment settings need checking (steps in #187). The owner's two follow-up jobs are **on `master` (#192, `9ea019c8b`), not deployed**: #189 (`resync_family_plans`) and #190 (promo code limits, plus a fix without which **no Paynow payment can start**). See `reports/HBEC-2026-12-24-owner-jobs-family-plans-and-promo-limits.md`. The repo moved to `restk-solutions/HBEC`; its CI workflow was switched back on 2026-12-24; Deploy and Security are still off. **Every student on a family counts towards its price**, linked independent students included (decided 2026-12-24). Payment secrets still use a weak cipher (owner's decision). See `reports/HBEC-2026-12-24-pr-187-179-176-review.md`.
- **2026-11-23:** Nine open PRs (#168–#176, all `winstonjthinker`) reviewed with the `code-review` skill. 6 bugs found and fixed directly on their PR branches: dead-code audit false-positive removal (#174), two seed scripts left importing the removed PyMuPDF (#175), a picture-kit content-safety exclusion that was both unenforced and already leaking into the generation LLM prompt (#173), and two diagram-geometry collisions — pie-chart adjacent-sector tone collision (#170) and triangle angle-label/bisector-construction collision (#171). 6 architecture/owner-decision items left as PR comments, not fixed. #168–#175 were subsequently merged to `experimental` (see line above); #176 remains open/draft (self-disclosed blocking regressions, correctly not merged). See `reports/HBEC-2026-11-23-pr-168-to-176-review-batch.md` and the 5 linked bug-log entries.
- **2026-11-23:** `master` fast-forwarded to `experimental`'s tip (`cd70a053e`, the 8 merged PRs above) — a clean fast-forward, no divergence. `scripts/deploy/manual-deploy-color.sh` run against green (inactive at the time): all 10 images built, all containers healthy, verified on `sha-cd70a05`, all signed service-links OK, required retrieval data present, secret parity OK. `.sha_green = cd70a05`. **Green is deployed and verified but NOT live** — cutover deliberately not run: the runbook's last step before cutover requires a human to sign into `staging-student.hbca.tech` through a dedicated debug Chrome profile with a real test account and exercise the actual changed features (`tests/uatt`'s `deployed` Playwright project connects over CDP to that session, by design — it cannot be run by an agent). Blue remains live and unaffected (`sha-4b4d5ae`, unchanged, 108+ commits behind). Next session picking this up: do the manual staging check, then run `scripts/deploy/manual-cutover.sh` when satisfied — see `docs/BLUE_GREEN_CUTOVER_RUNBOOK.md`.
- **Checked 2026-12-24:** blue live on `4b4d5ae`, green idle on `cd70a05`. **Do not deploy before PR #194 is on `master`** (gateway routes for two other projects). Paynow is switched off in production Admin and ZB is on, so the Paynow bug is not reaching customers. Two promo codes are active at 100%. The off-site backup copy fails (159.198.42.231 times out); local backups work.
- **2026-12-25:** #193 (link price warning) and #194 (deploy fixes) merged to `experimental` (`adef5097d`). Released to `master` with #195, #196, #198 to #200 and #202 to #205 as #207 (`d30d3f6bd`); #206 waits in #197. The Deploy workflow is switched on again, so **every push to `master` now deploys the idle colour**. The missing Payments image tag for blue was restored on the server. **Once that code is on the idle colour, do not save payment or email settings in staging Admin:** both colours share one database, new secrets are stored as `fernet::`, and the older live colour cannot read them. Run `reencrypt_settings_secrets --apply` only after cutover, and note that it also breaks a rollback to the older colour.
- **2026-12-25, deployed:** green (idle, `staging-*`) runs `1904280`; blue is still live on `4b4d5ae`. A push to `master` deploys the idle colour by itself, and `.env` on the server is the only source of settings (#211). `experimental` also holds #206, not released (#197). The running LiteLLM does not serve `image/gemini-flash` or `image/gemini-pro`; that needs its separate upgrade. Before cutover: decide on the 100% promo code and delete the blank one in live Admin.
- **Production:** `hbca-vps`, active colour **blue**. Caddy
  (`hbec-gateway`, `/etc/caddy/Caddyfile` generated by
  `scripts/deploy/render-caddyfile.sh` from `active_color=blue`) routes
  `student.hbca.tech`, `admin.hbca.tech`, `school.hbca.tech` → the `-blue`
  containers; `staging-*` domains always point at the *inactive* colour
  (green) and share the same live database.
- **Live artifacts:** blue = `sha-4b4d5ae` (live, unchanged), green =
  `sha-cd70a05` (deployed+verified 2026-11-23, matches `master`/`experimental`
  tip — **not yet live**, pending the manual pre-cutover check; see the
  2026-11-23 entry below). Both colours share
  one Postgres: `hbec-postgres` (alias `postgres`), reached through
  `hbec-main-pgbouncer`; databases `hbec`, `hbec_admin`, `hbec_schools`,
  `hbec_student`, `hbec_notifications`, `hbec_payments`, `hbec_litellm`.
  No colour has its own DB — drift bugs here are code-drift, not data-drift.
- **Pipelines:** `ci.yml` gates (job `deployable`, consumed by
  `scripts/deploy/wait-for-ci.sh`) then `cd.yml` on `master` builds every
  image and flips colour. As of 2026-11-20 `ci.yml` gained the missing
  `schools-backend-tests` job (the schools service had no CI at all).
  **GitHub Actions has produced no run since 2026-10-05** (billing-blocked
  per the runbooks) — deploys go through
  `scripts/deploy/manual-deploy-color.sh` + `manual-cutover.sh` on the
  VPS, and no CI job (new ones included) actually executes until Actions
  is unblocked.
- **2026-11-20:** Green deployed to `sha-f3a7535` on `hbca-vps` (verified: health, signed links, secret parity). Staging domains ready for QA testing.
- **2026-11-20:** PR #165 (Project Guide: SBP rubric-steered build loop) merged to `master` (`f3a75354b`).
- **2026-11-20:** PR #164 (question diagrams: triangle renderer + missing visual false alarm cleanup) merged to `master` (`26e7ce34e`).
- **2026-11-20:** PR #163 (Friday web research grounded in school work) merged to `master` (`f78dab05b`).
- **2026-11-20:** PR #162 (state machines + review queue concurrency fix) merged to `master` (`5ab7b34b5`). Earlier: school-creation email-normalization (`8e93138`) and schools `/health/ready/` (`3279947`) deployed to green.
- **2026-11-20:** school-creation email-normalization fix committed to
  `master` (`8e93138`) and deployed to the **inactive** colour (green =
  `sha-8e93138`, reached via `staging-*` domains); `active_color` still
  `blue` (`sha-4b4d5ae`), no cutover yet. Same commit added the
  `schools-backend-tests` CI job. See
  `Integrations_and_Auth/HBEC-2026-11-20-school-admin-cannot-login-mixed-case-email.md`.
- **Open:** school-admin credential delivery has no working channel in
  production (no `EMAIL_*` vars → console mail backend, no password reset
  anywhere) — see
  `DevOps_and_Infrastructure/HBEC-2026-11-20-school-admin-password-never-delivered.md`.
  The schools backend `/health/ready/` is fixed on green only (`3279947`, compose healthcheck now points at it); blue still 404 until cutover — see
  `DevOps_and_Infrastructure/HBEC-2026-11-20-schools-backend-has-no-readiness-probe.md`.

## Map
- `architecture/` — what the system looks like now (components, data flow,
  boundaries). Derivable from code in principle, kept here so an agent
  doesn't have to re-derive it every session.
- `decisions/` — **why** it's built this way, where "why" isn't visible
  from reading the code (alternatives considered, constraints, trade-offs
  accepted). Don't duplicate code-derivable facts here.
- `implementation/` — notes on specific non-obvious mechanisms (a tricky
  hook, an integration quirk) worth remembering without re-reading the
  code each time.
- `prompts/significant-tasks.md` — prompts that produced non-obvious
  architectural output worth reusing or referencing, not a log of every
  prompt.
- `change-history/` — dated entries, one per session/change that altered
  architecture or decisions. Not a diary of every commit — only entries
  that would otherwise force a re-read of git history to understand "how
  did we get here."

## Known gaps / don't trust this for
- Everything under `architecture/`, `implementation/`, `prompts/` is still
  the unfilled template (seeded 2026-11-19) — only `MAIN.md` and
  `decisions/authentication.md` carry real content as of 2026-11-20.
  Read the code, or `HBEC/CLAUDE.md`, `AGENTS.md`, `PRD.md`,
  `SYSTEM-AUDIT.md` at the repo root, rather than assuming this memory set
  has captured them.
- Service auth details beyond the schools/admin pair (student backend's
  token model, payments webhooks) were not re-verified this session.
- The repo root is littered with historical one-off scripts
  (`patch_*.py`, `fix_*.py`, `*.patch`); they are not a maintained API.
  Prefer the service code under `ADMIN/`, `STUDENT/`, `SCHOOLS/`, etc.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `HBEC-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `HBEC-`.
