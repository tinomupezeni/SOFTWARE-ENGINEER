# projectflow_backend's `.env` was tracked in git, with a live Gmail app password inside it

**Date:** 2026-12-07
**Project:** ProjectFlow (projectflow_backend)
**Environment:** Development (local checkout) — unverified whether production's `.env` is also git-tracked; same repo, so likely yes
**Severity:** High
**Status:** Workaround Applied (git tracking stopped going forward; the exposed credential itself has **not** been rotated yet — see Long-term Fix)

## Summary
`projectflow_backend/.env` was a tracked, committed file (not gitignored)
containing a live Gmail app password (`EMAIL_HOST_PASSWORD=...`) for
`restk.solutions@gmail.com`, used as `DEFAULT_FROM_EMAIL` for outgoing
ProjectFlow notification emails. It has been in git history since at
least commit `81eb5b7` ("email & in app notifications | task card").
Anyone with read access to this repository (or its history, even after a
future "fix" that just deletes the line) has had access to this
credential. **The actual secret value is deliberately not reproduced in
this log** — see `.env`'s git history directly if the value itself is
ever needed for rotation/verification.

## Symptoms
No user-visible symptom — this was found incidentally while adding
`GITHUB_WEBHOOK_SECRET`/`GITHUB_APP_SLUG` for the new GitHub-integration
feature. Before adding a new secret to `.env`, `git ls-files .env` was
checked as a precaution and returned the file as tracked, which is what
surfaced this.

## Environment Details
- **Server/Host:** Local dev checkout at `/home/shadowe/Projects/ProjectFlow/projectflow_backend`; same `.env` file exists in the production deployment per `settings.py`'s `_load_dotenv(BASE_DIR / ".env")`, so the same exposure likely applies there too (not independently confirmed this session).
- **Services Affected:** Outgoing transactional email (`EMAIL_HOST_USER`/`EMAIL_HOST_PASSWORD`, used by `send_branded_email` / Django's SMTP backend).
- **Related Components:** `.gitignore` (did not list `.env` at all — only `media/` was excluded).
- **Time First Observed:** 2026-12-07, while wiring up a new integration's secrets.

## Investigation Steps

### 1. Initial Diagnosis
Before writing `GITHUB_WEBHOOK_SECRET` into `.env`, ran a routine check —
`git ls-files .env` — to confirm the file wasn't tracked before putting a
new secret in it. It came back tracked.

### 2. Root Cause Analysis
```bash
cat .gitignore            # only listed media/
git ls-files .env         # confirmed .env is tracked
cat .env                  # EMAIL_HOST_PASSWORD=<redacted> present, in plaintext
git log --oneline -1 -- .env   # 81eb5b7, so it's been this way since that commit
```

### 3. Key Findings
- `.env` was never added to `.gitignore` — the omission, not a deliberate
  choice; only `media/` had ever been added for an unrelated reason
  (persistent-volume uploads).
- The exposed value is a **Gmail App Password**, not the account's own
  password — scoped to SMTP send, but still a live, usable credential for
  sending mail as `restk.solutions@gmail.com` until revoked.
- This is a general pattern risk, not unique to this one value: any
  future `.env` addition (which is exactly what this session was about to
  do, for `GITHUB_WEBHOOK_SECRET`) would have compounded the exposure with
  a second live secret.

## Root Cause
`.gitignore` never listed `.env`, so Django's own `_load_dotenv()`
convention (a local secrets file, by its very purpose meant to stay out of
version control) was committed like any other source file the first time
someone ran `git add` broadly in this directory.

## Prevention / Rule
**Guardrail:** `.env` (and any `*.env`, `.env.*` variant) must be listed in
`.gitignore` in every repo that uses `_load_dotenv`-style local secrets —
checked as a standing item before any commit that touches root-level
config files, and enforced by a pre-commit/CI check (e.g. a
`git diff --cached --name-only | grep -qE '(^|/)\.env'` guard that fails
the commit) rather than relied on as a one-time manual fix.

This closes the gap because the earlier omission was structural (nothing
ever told git to exclude it), not a one-off mistake by one commit — a
guard that runs on every commit catches it even if someone re-adds `.env`
by habit (e.g. `git add .`) later.

## Solution

### Immediate Fix
```bash
# .gitignore: added .env alongside the existing media/ entry
git rm --cached .env   # stops tracking it going forward; file stays on disk
```
`GITHUB_APP_SLUG` and `GITHUB_WEBHOOK_SECRET` (the new secrets this
session was adding) were written to this now-untracked `.env`, so they
never entered git history at all.

### Long-term Fix
**Not yet done — flagged to the user, action still outstanding:**
1. **Rotate the Gmail App Password** for `restk.solutions@gmail.com`
   (generate a new one in the Google Account's App Passwords page, revoke
   the old one, update the deployed `.env`/environment with the new
   value). Deleting the line from a future commit does **not** remove it
   from git history — rotation is the only real fix.
2. Decide whether to scrub the old value from git history (e.g.
   `git filter-repo`) — optional once rotated (the old value becomes
   inert), but worth doing if this repo is ever made more widely
   accessible.
3. Verify production's `.env` file is handled the same way (likely a
   separate file on the VPS, not necessarily fixed by this repo-level
   change — confirm directly on the server).
4. Add the pre-commit guard described above so this class of mistake is
   structurally blocked, not just manually remembered.

## Prevention
- [x] Configuration changes needed (`.gitignore` updated, `.env` untracked)
- [ ] Monitoring/alerts to add
- [ ] Documentation to update
- [ ] Code changes required (the pre-commit guard, not yet added)

## Related Issues
- Found while implementing the GitHub-integration feature — see
  `Project_Memory/ProjectFlow/decisions/github-integration.md`.

## References
- `projectflow_backend/.gitignore`
- `projectflow_backend/projectflow_backend/settings.py` (`_load_dotenv`)

---

**Resolved By:** Claude (session with tinomupezeni) — tracking issue only; credential rotation still pending the user's action.
**Time to Resolution:** Tracking fix: immediate. Credential rotation: outstanding.
