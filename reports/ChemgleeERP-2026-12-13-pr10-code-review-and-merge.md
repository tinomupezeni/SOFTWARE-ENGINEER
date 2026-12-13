# PR #10 code review, four bug fixes, and manual merge (CI blocked by account billing)

**Date:** 2026-12-13
**Project:** ChemgleeERP
**Type:** Code Review / Bug Fix / Merge Decision
**Status:** Completed

## Summary
Reviewed PR #10 ("Ledger views, payment terms, manufacturing OEE and unbuild,
waiting deliveries, analytics in every module") at `high` effort with
`--comment`, found and fixed 3 real bugs plus 1 unrelated pre-existing demo-seed
bug surfaced while verifying the fixes, confirmed the branch fully clean by
every local check (`pytest`, `lint-imports`, `makemigrations --check`), and
merged to `main` via `gh pr merge --admin` after GitHub Actions CI proved
unable to run at all due to a billing/spending-limit problem on the repo
owner's account — not a code or test failure.

## Context / Trigger
User instruction: "lets review this pr [#10] ... and lets merge if all is
clean," following the same workflow established for PR #9 (fix bugs
directly, flag architecture issues as PR comments only, merge if clean).

## Scope
Included: reviewing the diff for correctness bugs, fixing them directly on
`experimental`, verifying with the full backend test suite and import-linter,
and deciding how to proceed when CI itself could not execute.
Excluded: the two unrelated, still-open topics from earlier in the session
(a frontend login/demo-picker routing bug, and a broken WhatsApp "send
quotation" flow in `apps.sales`) — explicitly paused by the user to focus on
this PR, not addressed here.

## Method
Ran `/code-review high --comment` against PR #10 (forked background agent,
findings posted as inline PR comments automatically). All findings were
ordinary bugs, none architectural, so all were fixed directly per the user's
stated workflow rather than left as PR comments. After fixing, ran the full
local verification suite (`pytest -q`, `lint-imports`, `makemigrations
--check --dry-run`) rather than relying on CI alone, since CI was later found
to be unable to run. When CI showed all three jobs failing in exactly 2
seconds, used `gh run view <id>` to read the run's annotations before
concluding anything — this distinguished a genuine infra/billing block from
an actual test failure.

## Decisions & Findings
1. **CRM analytics Won-lead bucketing** (important) — bucketed by
   `close_date` instead of an actual won-transition timestamp; added
   `Lead.won_at` and fixed the selector. Full detail:
   [[ChemgleeERP-2026-12-13-crm-won-lead-analytics-bucketing]].
2. **Aged-balances FX rounding** (important) — by-currency ageing buckets on
   instalment-term documents didn't sum exactly to the GL total; applied the
   same last-piece-absorbs-remainder pattern already used in
   `terms.py::schedule()`. Full detail:
   [[ChemgleeERP-2026-12-13-aged-balances-fx-bucket-rounding]].
3. **Payment-term setter no-op guard** (nit) — missing guard, inconsistent
   with sibling setters added in the same PR. Full detail:
   [[ChemgleeERP-2026-12-13-payment-term-noop-history-spam]].
4. **Demo seed VAT time-bomb** (found independently, not from the review) —
   while re-running the full suite to verify the above 3 fixes, discovered 4
   test failures caused by a pre-existing, date-drift-triggered bug in
   `demo/flows.py`'s `bill()` helper (missing ADR 0033 supplier tax invoice
   reference). Rigorously confirmed via a `git worktree` comparison against
   `main` that this predated PR #10 and was not a regression to attribute to
   it — fixed anyway since it was blocking the suite from being green. Full
   detail: [[ChemgleeERP-2026-12-13-demo-seed-vat-time-bomb]].
5. **CI could not run at all** — `gh pr checks 10` showed all three jobs
   (`backend (sqlite)`, `frontend`, `backend (postgres)`) failing in 2
   seconds after the push. `gh run view` annotations read: "The job was not
   started because recent account payments have failed or your spending
   limit needs to be increased. Please check the 'Billing & plans' section in
   your settings." This is an infrastructure/billing issue on the repo
   owner's GitHub account, entirely outside code quality and outside my
   ability to fix. Decision: since local verification (full `pytest -q` exit
   0, `lint-imports` 29/29 kept, clean `makemigrations --check`) was already
   green and equivalent in substance to what CI checks, and the user
   explicitly asked to skip CI and merge manually, merged via `gh pr merge 10
   --merge --admin` to bypass the blocked (not failing) required checks.

## Changes Made
- Commit `e4bc664` — CRM Won-lead bucketing fix (`won_at` field + migration).
- Commit `7327fbb` — aged-balances FX rounding fix.
- Commit `5b561b3` — payment-term no-op guard.
- Commit `94b2415` — demo seed vendor tax-invoice-reference fix.
- All four pushed individually to `experimental` immediately, per the user's
  standing continuous-push instruction.
- PR #10 merged into `main` as merge commit `2dceb02` at
  2026-12-13T16:27:23Z via `gh pr merge 10 --merge --admin`.

## Verification
- Full backend `pytest -q`: exit code 0, clean, after all 4 fixes.
- `lint-imports`: 29 kept, 0 broken.
- `python manage.py makemigrations --check --dry-run`: no changes detected.
- GitHub Actions CI: could not execute (billing block on repo owner's
  account) — not used as a merge gate; local verification substituted for it
  with the user's explicit go-ahead to skip CI.

## Follow-ups / Deferred
- Repo owner needs to resolve the GitHub Actions billing/spending-limit issue
  in Settings → Billing & plans before CI can run again on this repo; no
  action possible from this side.
- Two topics paused earlier in the session remain open and unaddressed:
  the frontend login/demo-picker routing bug (needs a live browser to
  reproduce) and the broken WhatsApp "send quotation" flow in `apps.sales`
  (blocked by a module-layering constraint — `documents` already depends on
  `apps.sales.public`, so `sales` can't import `documents.public` without a
  cycle; needs a decision on where the real fix should live).

## References
- [[ChemgleeERP-2026-12-13-crm-won-lead-analytics-bucketing]]
- [[ChemgleeERP-2026-12-13-aged-balances-fx-bucket-rounding]]
- [[ChemgleeERP-2026-12-13-payment-term-noop-history-spam]]
- [[ChemgleeERP-2026-12-13-demo-seed-vat-time-bomb]]
- PR: `winstonjthinker/ChemgleeERP#10`, merge commit `2dceb02f5c41b3a99a28ebb5b3431e2397076fcc`.

---

**Completed By:** Claude Sonnet 5 (Claude Code)
**Duration:** Single session
