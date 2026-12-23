# Forge API: blank `--by` on approve silently falls back to the server's OS user

**Date:** 2026-12-23
**Project:** Frugal
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
While building the Phase 4 Forge web UI's "Approve for deploy" action,
reading `cli/commands_core.py`'s `cmd_approve` before wiring the new
`POST /api/forge/approve/{verdict_id}` route against it surfaced a case
that would have quietly undermined the human-approval identity guarantee
(ADR-005) the moment the API passed through an empty name.

## Symptoms
None observed in production — caught by source review before the
endpoint was ever exposed to the frontend, not by a failure in the field.

## Environment Details
- **Server/Host:** local dev (`uvicorn api.main:app`)
- **Services Affected:** `api/forge.py` (`/forge/approve/{verdict_id}`), `cli/commands_core.py::cmd_approve`, `deploy_actor/human_approval.py`
- **Related Components:** ADR-005 (human-approval gate before any candidate reaches `live.py`)
- **Time First Observed:** 2026-12-23, during Phase 4 backend construction, before any live call was made

## Investigation Steps

### 1. Initial Diagnosis
Before wiring `approve`/`deploy`/`rollback` into the API, each CLI
subcommand's source was read directly (not just its `--help`) to confirm
exactly what arguments it required and how it behaved when called
non-interactively, since the API always invokes it as a subprocess with
`stdin` not a TTY.

### 2. Root Cause Analysis
```python
# cli/commands_core.py, cmd_approve
approver = args.by or getpass.getuser()
...
if not args.by and sys.stdin.isatty():
    entered_by = input(f"Approver [{approver}]: ").strip()
    ...
```
In an interactive terminal, an operator who runs `frugal approve <id>`
with no `--by` gets a confirmation prompt showing `getpass.getuser()` as
a suggested default — a reasonable UX for a human sitting at a keyboard
who can see and correct it. But `args.by or getpass.getuser()` evaluates
the fallback for *any* falsy `--by`, including an empty string, not just
`None`. And the `sys.stdin.isatty()` guard means that fallback happens
**silently, with no prompt at all**, whenever the command is invoked
non-interactively — exactly how a backend API's subprocess call to this
CLI behaves.

### 3. Key Findings
- `args.by or getpass.getuser()` treats `""` the same as "not provided."
- The interactive confirmation step that makes the fallback safe for a
  human at a terminal is unreachable from a non-TTY caller.
- Nothing downstream (`deploy_actor/human_approval.py`) re-validates that
  the approver string reflects an actual human decision — it trusts
  whatever string `cmd_approve` hands it.

## Root Cause
A CLI ergonomics convenience (suggest the OS user as a default approver
name for a human to confirm or override) has no safe non-interactive
behavior, and the API's job is specifically to be a non-interactive
caller of this same command.

## Prevention / Rule
**Guardrail:** Any new HTTP route that wraps a CLI command accepting an
identity/approval argument must validate that argument itself before
building the subprocess call — never rely on the wrapped command's own
interactive-only safeguards, since those are unreachable from a
non-TTY invocation by construction.

This closes the gap because the guardrail catches exactly the condition
(`by` falsy) that the CLI's own interactive prompt would have caught for
a human, at the one layer (the API) that is guaranteed to always run
non-interactively.

## Solution

### Immediate Fix
`api/forge.py`'s `/forge/approve/{verdict_id}` route now rejects a
blank/whitespace-only `by` before ever building the CLI subprocess call:
```python
@router.post("/approve/{verdict_id}")
def approve(verdict_id: str, by: str, notes: str = ""):
    if not by.strip():
        raise HTTPException(status_code=400, detail="An approver name is required.")
    return _call_text(["approve", _safe_id(verdict_id), "--by", by.strip(), "--notes", notes])
```
Verified live: `POST /api/forge/approve/<verdict_id>?by=%20` (whitespace)
→ `400`, before the CLI subprocess is ever invoked.

### Long-term Fix
The frontend's `CandidateDrawer` approval form also disables the
"Approve for deploy" button until a non-empty name is typed
(`web/src/components/CandidateDrawer.tsx`), so the 400 path is a backend
safety net, not the primary UX.

## Prevention
- [x] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none yet; a future hardening could log
      every approve attempt (accepted or rejected) to a durable audit
      trail distinct from `deploy_actor/version_ledger.jsonl`
- [x] Documentation to update — this entry; cross-referenced from
      `Project_Memory/FRUGAL/MAIN.md`
- [x] Code changes required — done, see Immediate Fix

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase4-forge-web-ui.md`

## References
- `cli/commands_core.py::cmd_approve`
- `api/forge.py`
- ADR-005 in `Docs/DECISIONS_LOG.md`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** Caught and fixed before the endpoint was ever called live; ~10 minutes.
