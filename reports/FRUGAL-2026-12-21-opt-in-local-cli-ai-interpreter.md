# FRUGAL V1.4 — Opt-In Local-CLI AI Interpreter Panel (Zero API Keys)

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** Feature Delivery
**Status:** Completed

## Summary
Added an opt-in, zero-API-key `AI INTERPRETER` panel to Frugal's Textual TUI that rides strictly on locally authenticated coding agent CLIs (`claude`, `agy`, `codex`, `gemini`) in non-interactive, read-only/print-only subprocess isolation. Hidden and completely idle by default — zero AI CLI calls ever execute on startup or during `o`/`p` probe cycles until the operator explicitly presses `a` or runs `/ai`.

## Context / Trigger
Operators wanted an on-demand plain-English interpreter inside the TUI to explain live sweeps, summarize deduplicated findings, and recommend immediate next actions using their existing local agent subscriptions (`claude`, `agy`, `codex`, `gemini`) without API keys or background token spend.

## Scope
**Included:**
- `ai/agent_bridge.py`: `shutil.which` auto-detection (`claude`, `agy`, `codex`, `gemini`), `config.toml` (`ai_agent = "auto" | ...`, `ai_timeout_s = 45`) + env overrides (`FRUGAL_AI_AGENT`, `FRUGAL_AI_TIMEOUT_S`), read-only/tool-less CLI command builders (`claude -p --safe-mode --tools ""`, `agy --print --sandbox`, `codex exec --sandbox read-only --ephemeral`, `gemini -p "" --approval-mode plan`), isolated temp `cwd` + stripped enclosing env vars, cooperative `threading.Event` cancellation, and graceful quota/auth/timeout handling.
- `ai/snapshot.py`: compact plain-text serializer of live target, scope, sweeps, health, CB state/cooldown, Swarm tools, grouped deduplicated incidents, IGM 4-gate pipeline, and last 20 event log lines + strict 3-section prompt (`What's Happening`, `Key Risks / Findings`, `Recommended Next Action`).
- `cli/tui/textual_app.py`, `cli/tui/textual_app.tcss`, `cli/tui/commands.py`: hidden-by-default transparent `#pane-ai` panel (`[ ✳ AI INTERPRETER · via <agent> ]`), background Textual `@work(thread=True)` worker, animated `CLAUDE_GLYPHS` spinner + live elapsed timer, `a` / `/ai` toggle, `r` / `/ai refresh`, `c` clipboard copy when focused, and `/ai <agent>` switcher.
- `cli/commands_doctor.py`: lightweight `local_ai_agents` check showing detected CLIs without sending any prompt.
- `config.py`, `pyproject.toml`, `tests/test_ai_interpreter.py`.

**Excluded:**
- Automatic/background AI calls on startup or probe cycles (explicitly prohibited by design and enforced by unit test).
- Direct HTTP API key paths (zero API keys required).

## Method
1. Reused Frugal's proven CLI isolation contract from `igm/llm_backend.py` and extended it with `gemini` (`--approval-mode plan`) and cooperative `Popen` cancellation so closing the panel (`a`) terminates any in-flight CLI cleanly.
2. Verified both deterministic mocked tests (proving zero idle invocations, quota error handling, copy, and toggle) and a real live invocation via the local `claude` CLI against live Frugal telemetry.

## Decisions & Findings
- **Lazy staleness check on panel reopen:** Reopening `#pane-ai` with `a` only invokes the local CLI if no interpretation exists yet, the previous run errored, the live state signature `(sweeps, incidents, errors, cb_state)` changed, or >60s elapsed — avoiding unnecessary duplicate invocations while keeping `r` for explicit manual refresh.

## Changes Made
Committed and pushed to `/home/shadowe/Projects/Frugal` on `main` (`077ef79`, 10 files, `+968/-7`).

## Verification
- `frugal doctor`: `[PASS] local_ai_agents  detected: claude, agy, codex, gemini · active=claude (config ai_agent=auto)`.
- `.venv/bin/python -m pytest tests/test_ai_interpreter.py tests/test_textual_tui.py tests/test_probe_loop_and_cli.py -v`: **21 passed** (16/16 re-run after subtitle tweak).
- Live TUI verification (`FrugalTextualApp()` pressing `a` with real local `claude` CLI, zero API keys):
  - Startup & idle: hidden, 0 CLI calls.
  - Press `a`: opened `[ ✳ AI INTERPRETER · via claude ]` with transparent background; real `claude` CLI returned concise 3-section interpretation in **`6.36s`** accurately summarizing Cycle #53, rejected `UPGRADE_REQUEST-11147bddfda9` Gates 1–2, grouped `sensitive_endpoint_exposure` & `missing_hsts` findings, and concrete next remediation steps.
  - Press `a` again: closed cleanly.

## Follow-ups / Deferred
- None.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `077ef79`

---

**Completed By:** Antigravity
**Duration:** ~12 minutes
