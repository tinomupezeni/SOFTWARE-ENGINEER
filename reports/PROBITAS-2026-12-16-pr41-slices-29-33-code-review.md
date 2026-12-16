# PR #41 (Slices 29–33) Code Review & Bug Fixes

**Date:** 2026-12-16
**Project:** PROBITAS
**Type:** Code Review
**Status:** Completed

## Summary
Reviewed `restk-solutions/ProbitasCo` PR #41 ("Slices 29–33: role workspaces, separation of concerns, UX, analytics and the UX backlog", `experimental` -> `main`) against `SOFTWARE-ENGINEER` Guide 24 (Code Review) and ProbitasCo's `CLAUDE.md` architecture rules. Fixed 3 bugs directly on `experimental` (`519df91`) with regression tests, and posted a structured Conventional Comments review on PR #41 covering one blocking repo-hygiene issue (8.2 MB of corrupted third-party `.ttf` files) and four non-blocking architectural/scale recommendations.

## Context / Trigger
User requested a code review of PR #41 using the `SOFTWARE-ENGINEER` Code Review guide, fixing bugs directly and leaving PR review comments for architectural issues.

## Scope
- **Included:** Backend diff across `apps/bff`, `apps/reporting`, `apps/inventory`, `apps/recovery`, `apps/approvals`, `apps/payables`, `apps/audit`, `apps/sync`, `apps/credit`, `apps/growers`, `config/settings`; frontend diff across `src/app`, `src/features/shell`, `src/features/growers`, `src/features/remittances`, `src/features/controlTower`, `src/features/payables`, `src/features/approvals`, `src/shared`; `.claude/hooks` and `.claude/settings.json`; vendored `.claude/skills`.
- **Excluded:** Visual inspection of regenerated PNG screenshots under `docs/screenshots/` and running Playwright e2e (local `node_modules` did not have `@playwright/test` installed).

## Method
Followed `Principal_Engineer/engineering-guides/24. Code Review.md`:
1. Computed Change Risk Score (`(5 + 4 + 4) × 1.0 = 13`, Tier 3 High).
2. Executed deterministic gates locally (`make lint` in Docker, backend pytest for Slices 29–33 + reporting, frontend `eslint` and `vitest`).
3. Audited authorization boundaries (BFF `shell.py` vs `views.py`), financial/pricing logic (`preview_issue` / `_evaluate`), query/scale patterns, HTML5 form validation, multi-role workspace routing, and repository hygiene.
4. Fixed concrete bugs with regression tests on `experimental`; posted architectural and governance findings on PR #41 using Conventional Comments.

## Decisions & Findings
- **Bugs fixed directly (`519df91`):**
  1. `IssueForm.tsx` `step="1"` blocked fractional quantities despite `inputMode="decimal"` and backend `DecimalField` (`0.001` precision) — logged in `Frontend_and_UI/PROBITAS-2026-12-16-issue-form-step-blocks-decimals.md`.
  2. `workspace.ts::workspaceAddress()` misrouted `/growers/new` and `/growers/:id/register` for multi-role users holding `APPROVER`/`FINANCE` + `MANAGEMENT` — logged in `Frontend_and_UI/PROBITAS-2026-12-16-workspace-redirect-grower-registration.md`.
  3. `backend/apps/reporting/services/analytics.py::hours()` typed `seconds: int` despite `median_hours()` passing `Decimal`; widened to `int | Decimal`.
- **Architectural / governance review comments left on PR #41:**
  - `issue (blocking)`: 8.2 MB of corrupted `.ttf` files (`0xefbfbd` UTF-8 replacement bytes) committed in `.claude/skills/canvas-design/canvas-fonts/` — should be removed before merging into `main`.
  - `issue (non-blocking)`: `backend/apps/audit/selectors.py:39-40` imports `apps.accounts` inside `evidence_files_visible_to()`, bypassing the spirit of import-linter contract #18 (`audit is a leaf: it imports only core`).
  - `suggestion (non-blocking)`: `decision_durations()` runs uncached on every approvals inbox load and loads 90 days of decisions into Python; consider Postgres `PERCENTILE_CONT` or caching before scale grows.
  - `suggestion (non-blocking)`: `short_reasons()` blanks out when a new unmatched monthly remittance is opened; confirm whether falling back to the latest *matched* remittance is preferred.
  - `suggestion (non-blocking)`: `App.test.tsx:133` checks a hardcoded subset of `api/*` modules; align with `guard_web_boundaries.py` (all `api/*` except `types`).

## Changes Made
- `restk-solutions/ProbitasCo` (`experimental`, commit `519df91`):
  - `frontend/web/src/features/growers/components/IssueForm.tsx`
  - `frontend/web/src/features/growers/Growers.test.tsx`
  - `frontend/web/src/features/shell/workspace.ts`
  - `frontend/web/src/app/App.test.tsx`
  - `backend/apps/reporting/services/analytics.py`
- Posted review comment on `restk-solutions/ProbitasCo#41` via `gh pr review 41 --comment`.

## Verification
- Backend `make lint` (Docker): PASS (ruff, 32/32 import-linter contracts, 17/17 ledger immutability models).
- Backend pytest (Slices 29–33 acceptance + reporting unit tests): 197 passed in 59.52s; post-fix reporting unit tests: 5 passed.
- Frontend `eslint .`: PASS.
- Frontend `vitest run`: 211/211 pre-fix; 24/24 targeted (`Growers.test.tsx` + `App.test.tsx`, including 2 new regression tests) post-fix.

## Follow-ups / Deferred
- Author (`winstonjthinker`) to remove corrupted `.claude/skills/canvas-design/canvas-fonts/` before merging PR #41 into `main`.
- Product/lead sign-off on PR #41 human checkpoint questions `OQ-72`, `OQ-73`, `OQ-74`.
- Org-admin fix for GitHub Actions `startup_failure` on `restk-solutions/ProbitasCo`.

## References
- `Frontend_and_UI/PROBITAS-2026-12-16-issue-form-step-blocks-decimals.md`
- `Frontend_and_UI/PROBITAS-2026-12-16-workspace-redirect-grower-registration.md`
- `Principal_Engineer/engineering-guides/24. Code Review.md`
- `restk-solutions/ProbitasCo` PR #41, commit `519df91`

---

**Completed By:** Antigravity
**Duration:** ~25 minutes
