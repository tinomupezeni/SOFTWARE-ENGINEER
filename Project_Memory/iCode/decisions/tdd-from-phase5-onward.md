# Decision: build iCode test-first from Phase 5 onward

**Date:** 2026-12-20

## Context
Phases 0–4 were built implementation-first and verified afterward via
manual CLI demos recorded in README.md and change-history entries. The
user explicitly asked, starting with Phase 5's MCP work, to follow TDD
going forward.

## Decision
For all iCode work from this point on: write the test (unit and/or
integration) first, run it and confirm it fails for the expected reason
(missing function, unrecognized CLI subcommand, etc.) — a compile error
counts as a valid "red" in Rust — then implement just enough to make it
pass, then move on. Don't write the implementation first and backfill
tests.

Applied for the first time in the MCP work:
`src/mcp.rs`'s 6 unit tests for the pure `handle()` dispatch function,
and `tests/mcp_stdio.rs`'s real-stdio-framing integration test, were
both written and run to a confirmed failure before `handle` or
`mcp-serve` existed.

## How this interacts with the project's existing verification style
Phases 0–4 already had a habit of manual, recorded verification (CLI
demos in README.md, hash comparisons, before/after checks) — that
instinct was good and should continue, but as automated tests where
practical rather than as manual-only steps a future session has to
re-run by hand to re-confirm. Prefer:
- A unit test for pure logic (contract checks, protocol dispatch) —
  cheap, fast, no process spawning.
- An integration test (`tests/*.rs`) when the thing being proven is
  genuinely about a process boundary (real stdio framing, a real
  subprocess) — as already done for `tests/dap_guard.rs` and
  `tests/mcp_stdio.rs`.
- The README.md manual-demo style is still valuable as human-readable
  documentation of *what* a feature does and why, but shouldn't be the
  *only* evidence a feature works going forward — pair it with a test
  where one is practical.

## Consequences
- Phases 0–4's existing code has no automated test suite covering it
  (Phase 0–4 modules: `ir`, `contract`, `engine`, `index`, `manifest`,
  `vcs`, `review`) — only the DAP bridge (Phase 5) and MCP (Phase 5) do.
  Backfilling tests for Phases 0–4 is not mandated by this decision (no
  "go back and retrofit everything" rule), but any future *change* to
  those modules should add a test for the specific behavior being
  changed, following this decision's practice rather than reverting to
  implementation-first.
- A future session proposing to "just implement it and test manually
  after" for new iCode work should be flagged against this decision.
