# 2026-12-20 — Phase 5: minimal ACP speaking

## What changed
Added `src/acp.rs` to the iCode project: a minimal ACP (Agent Client
Protocol) agent implementation — `initialize`, `session/new`,
`session/prompt` (synchronous, no streaming), `session/cancel`
(no-op ack) — plus the `icode acp-serve` CLI subcommand and
`tests/acp_stdio.rs`.

This is the ACP half of the user's "keep going into ACP/MCP" request;
MCP was completed in the prior increment (see
`2026-12-20-phase5-mcp-tdd.md`).

## How it was verified
- 5 unit tests on `AcpState::handle` (initialize, session/new,
  known-session prompt, unknown-session prompt error, unknown method).
- `tests/acp_stdio.rs` spawns `icode acp-serve` and round-trips real
  newline-delimited JSON-RPC over its stdin/stdout: initialize →
  session/new → session/prompt → stdin close → clean exit.
- Full suite: 15 tests passing (11 lib unit tests — ACP 5, MCP 6 — plus
  2 DAP, 1 ACP stdio, 1 MCP stdio integration test).

## Scope limits (stated up front, not discovered later)
- **Wire framing is an unverified assumption**, not a confirmed spec
  fact. Research for this (via a web-fetch subagent against
  agentclientprotocol.com's overview/initialization/session-setup/
  prompt-turn pages) found JSON-RPC message *shapes* but no explicit
  statement of stdio framing; the file-system spec page returned a
  tool-side fetch refusal ("unable to verify domain is safe"), so it
  was never read either. Newline-delimited framing (MCP's own
  convention) was assumed by analogy, not confirmed. This must be
  checked against the protocol's schema page or a real ACP client
  before this bridge is trusted in production.
- No `session/update` streaming (`agent_message_chunk`, `tool_call`,
  `plan`, etc.) — a prompt turn is answered synchronously in one shot.
- No `fs/read_text_file`/`fs/write_text_file`, no `session/load`, no
  authentication.
- TDD was applied more loosely than the MCP increment: the test file
  was written complete and confirmed to fail as a whole (module not
  wired into `lib.rs`) rather than driven through tighter per-test
  red/green cycles. This is recorded explicitly rather than implied to
  match the stricter MCP precedent.

## Related
- `decisions/tdd-from-phase5-onward.md` — the TDD practice this work
  was (loosely) measured against.
- `2026-12-20-phase5-mcp-tdd.md` — the MCP half of this same user
  request, done with tighter TDD discipline.
