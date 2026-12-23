# Phase 4: Forge web UI — Upgrade Queue, Candidate Diff Viewer, IEM Scorecard, dual-gated deploy/rollback

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build (Phase 4 of the Scout/Forge v2 web UI pivot)
**Status:** Completed

## Summary
Built the Forge side of the local-first web UI: a Scout/Forge mode
switcher in the shell, an Upgrade Queue view (open upgrade requests +
evaluate action + generated candidates list), a Candidate Diff Viewer
(real unified diff rendered with colored +/- lines), an IEM Scorecard
(per-gate pass/fail from the real evaluation record), dual-gated
Approve → Deploy controls that require an operator-typed name, and a
Deployments view with Rollback. All of it reads and drives the existing
CLI/pipeline through the Phase 1–3 backend trust boundary — the API adds
no new authority beyond what a human at the terminal already had.

## Context / Trigger
Direct continuation of the user's `v2` plan (Scout/Forge split, local-
first web UI) after Phases 1–3 (backend scaffolding + gap closing, Scout
web UI, Evidence Graph + verified-only reporting). User said "phase 4,"
referring to the Forge web UI scoped in the original product document.

## Scope
**Included:**
- Backend: five new read-only `api/forge.py` routes
  (`GET /candidates`, `GET /candidates/{id}`, `GET /verdicts`,
  `GET /verdicts/{id}`, `GET /deployments`) reading straight off disk
  (candidates/, iem/verdicts/, deploy_actor/version_ledger.jsonl —
  no CLI listing commands exist for these), plus fixing the existing
  `approve`/`deploy`/`rollback` routes to actually work.
- Frontend: Forge API client methods, two new views (`UpgradesView`,
  `DeploymentsView`), three new shared components (`DiffView`,
  `IemScorecard`, `CandidateDrawer`), and a Scout/Forge mode switcher in
  `App.tsx` with its own tab rail and accent color (critical/red for
  Forge vs. signal/amber for Scout, reinforcing "this side touches live
  tools").

**Excluded:**
- A CLI listing command for candidates/verdicts/deployments — reading
  the filesystem directly in the API layer was judged sufficient and
  lower-risk than adding new CLI surface for read-only data that doesn't
  cross a trust boundary.
- An audit trail for approve attempts separate from
  `deploy_actor/version_ledger.jsonl` — noted as a future hardening in
  `FRUGAL-2026-12-23-forge-api-approve-blank-approver-fallback.md`, not
  built now.
- A per-run evidence trace for *which* probe run's data fed a given
  upgrade request — out of scope for Phase 4, already deferred in
  Phase 3's Evidence Graph notes.

## Method
Backend-first, verified against the real CLI before any frontend code
was written: every `approve`/`deploy`/`rollback` CLI invocation was run
directly via `uv run frugal <cmd> --json` first to see its actual
argument contract and output shape, rather than assuming from the CLI's
`--help` or from reading argparse definitions alone — this is what
caught the `--json` incompatibility and the blank-approver fallback
before they became frontend bugs. Frontend built to match backend
response shapes exactly (`web/src/lib/types.ts` written from the live
curl responses). Design followed the same console/HUD aesthetic
established in Phases 2–3, with one new semantic choice: Forge's accent
color is `--color-critical` (red) rather than `--color-signal` (amber),
since Forge actions carry real risk (self-modifying code reaching
`live.py`) that Scout's read/probe actions don't — the color system
communicates that distinction rather than just varying for variety.

## Decisions & Findings
- **`approve`/`deploy`/`rollback` CLI subcommands don't accept `--json`
  at all** (confirmed via direct CLI testing: `uv run frugal approve
  --json` → `error: unrecognized arguments: --json`). The Phase 1
  `cli_bridge.run_cli()` auto-appends `--json` by default, which would
  have broken these three routes outright. Added `_call_text()` in
  `api/forge.py` (`run_cli(args, json_output=False)`) for these three
  routes specifically.
- **Blank `--by` on approve silently falls back to the server's OS
  username** (`cli/commands_core.py::cmd_approve`: `args.by or
  getpass.getuser()`, with the interactive confirmation prompt that
  makes this safe for a human unreachable from a non-TTY caller like the
  API). Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-api-approve-blank-approver-fallback.md`.
- **Single-candidate detail endpoint omitted `latest_verdict`** that the
  list endpoint computed, caught via screenshot review (drawer showed
  "no verdict" for a candidate the list correctly badged "approved for
  review"). Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-candidate-detail-missing-latest-verdict.md`.
- **Path-traversal defense-in-depth:** added `_safe_id()` (regex
  `^[A-Za-z0-9_-]+$`) on every candidate/verdict/deploy ID used to build
  a filesystem path, plus a `config.ROOT`-containment check inside
  `get_candidate_diff`'s file-reading helper for the
  `base_source_read`/`diff_or_new_artifact` paths read from
  `candidate.json`. No live exploit found; added proactively since these
  IDs reach `Path()` construction directly.
- **Candidate diff can legitimately be empty** — a candidate whose
  change has already been deployed has `base_source_read` and
  `diff_or_new_artifact` now identical on disk. Confirmed not a bug by
  cross-checking the deployment ledger (`CAND-LLM-e5d8c8a2` appears in
  both `deployments` and as an empty-diff candidate, consistently).

## Changes Made
- `api/forge.py` — `_call_text`, `_safe_id`, `_verdict_by_candidate`,
  `list_candidates`, `get_candidate_diff` (fixed to attach
  `latest_verdict`), `list_verdicts`, `get_verdict`, `list_deployments`,
  and fixed `approve`/`deploy`/`rollback` to use `_call_text`.
- `web/src/lib/types.ts` — `UpgradeRequest` (replacing the old minimal
  Phase-1 placeholder of the same name), `Candidate`, `CandidateDiff`,
  `BenchmarkResult`, `RegressionResult`, `Verdict`, `VerdictSummary`,
  `Deployment`.
- `web/src/lib/api.ts` — `listCandidates`, `getCandidateDiff`,
  `listVerdicts`, `getVerdict`, `approveVerdict`, `deployVerdict`,
  `listDeployments`, `rollbackDeploy`.
- `web/src/components/DiffView.tsx` (new) — colored unified-diff
  renderer (`+` verify/teal, `-` critical/red, `@@` signal/amber).
- `web/src/components/IemScorecard.tsx` (new) — gate pass/fail rows,
  regression rows, resource metrics line, gates-passed/total summary.
- `web/src/components/CandidateDrawer.tsx` (new) — diff + scorecard +
  dual-gated approve/deploy flow, approver-name required before the
  Approve button enables.
- `web/src/views/forge/UpgradesView.tsx`, `DeploymentsView.tsx` (new).
- `web/src/App.tsx` — Scout/Forge mode switcher (amber vs. critical
  accent), Forge tab rail (Upgrade queue, Deployments).

## Verification
- `npm run build` (tsc -b + vite build) — clean, zero errors, after
  fixing one TS18047 null-narrowing issue in `CandidateDrawer.tsx`.
- All backend routes curl-tested against real data before frontend
  work started (see Decisions & Findings).
- Headless-Chromium (Playwright, installed temporarily per the session's
  established pattern since no Chrome extension is connected in this
  environment) screenshot pass covering: Upgrade queue + 31 real
  candidates list, candidate drawer for an already-deployed candidate
  (empty diff, correctly explained, Deploy action shown since already
  approved), candidate drawer for an unapproved candidate showing a real
  non-empty diff (a new arsenal JSON profile) and the 4-gate IEM
  scorecard with the approval form correctly disabled until a name is
  typed, and the Deployments ledger with 5 real deploy records and
  working Rollback buttons. Zero browser console errors across all
  screenshots. Playwright uninstalled again afterward; no screenshot
  scripts left in the repo.

## Follow-ups / Deferred
- No durable audit trail for rejected/attempted approvals (only
  successful ones land in `version_ledger.jsonl`) — noted as a future
  hardening in the approver-fallback bug entry, not built now.
- `DEPLOY-e3c67521947d` in the existing ledger shows `approved_by:
  "--by"` — a pre-existing artifact of an earlier manual CLI invocation
  (before this session's blank-approver fix existed), left as historical
  data, not corrected retroactively.
- Both servers restarted (`uvicorn api.main:app` on :8787, `npm run dev`
  on :5173) for the user to view in their own browser, per the pattern
  established after Phases 1–3.

## References
- `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-api-approve-blank-approver-fallback.md`
- `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-candidate-detail-missing-latest-verdict.md`
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-v2-scout-forge-web-ui-pivot.md` (original plan)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** One session, continuing directly from Phase 3.
