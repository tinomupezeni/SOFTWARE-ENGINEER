# Decision: Rust core + protocol-level (JSON-RPC) compatibility shim

**Date:** 2026-12-20

## Context
iCode needs: (a) a systems-level core doing fast incremental parsing,
process/capability sandboxing, and contract checking across potentially
dozens of concurrent agent sandboxes; (b) access to the existing
LSP/DAP/MCP/ACP ecosystem so iCode isn't rebuilding a decade of language
tooling from scratch; (c) a UI that stays responsive under (a).

## Decision
- **Core (edit-IR engine, contract checker, sandbox orchestrator,
  capability-manifest enforcement): Rust.**
  - Systems-level: Landlock/seccomp/microVM sandboxing, tree-sitter,
    LSP/DAP client libraries all have first-class Rust support.
  - No GC pauses while resident across many parallel agent sandboxes.
  - Memory safety without a runtime, matching the verification-minded
    posture of [[contract-driven-architecture]] — a Rust-shaped IR is
    easier to reason about formally than a dynamically-typed one (and
    mirrors Rattle's own Rust-like source language).
  - Zed proved Rust-native (GPUI) beats Electron-based competitors on
    perf; same logic applies here.
- **Compatibility shim: JSON-RPC over stdio** (LSP, DAP, ACP, MCP) —
  language-agnostic by construction. Existing TypeScript/Python/Go
  language servers and VS Code-ecosystem tools plug in unmodified; iCode
  only needs to speak the protocol, not the extension's language.
- **UI: Rust-native (Tauri+Rust or GPUI-style), not Electron/TS** — avoids
  a second language in the hot path and keeps perf parity between UI and
  core.

## Alternatives considered
- **TypeScript/Node core (VS Code's own stack):** rejected — inherits the
  single-human-buffer assumptions `researcg.md` identifies as the actual
  ceiling (point 6: extension API limits, stateful LSP sidecars), and
  Node's GC/single-thread model is a poor fit for many concurrent sandbox
  processes.
- **Go:** viable alternative for the sandbox orchestrator specifically
  (strong concurrency primitives), but weaker tree-sitter/LSP client
  ecosystem and no shared type system with a Rust UI; rejected to avoid
  a two-systems-language split without a clear payoff.
- **Full rewrite of all extensions/language servers in Rust:** rejected —
  unnecessary; the protocol shim gets this for free.

## Status
Decided but **not yet validated against a prototype** — revisit after
Phase 1 (see `architecture/phased-build-plan.md`) if the edit-IR engine
or sandboxing primitives turn out to fight Rust's ownership model harder
than expected.

## Consequences
- Contributors need Rust fluency for core work; protocol-shim-only
  contributions (new LSP/DAP adapters) don't.
- Any future session proposing a second core-language (e.g. "let's just
  prototype the contract engine in Python/TS for speed") should flag that
  against this decision rather than silently drifting from it.
