# iCode — Memory Index

**Last updated:** 2026-12-20
**Project repo:** /home/shadowe/Projects/iCode (not yet a git repo — pre-code research/design phase)
**One-line what-it-is:** An IDE built natively for coding agents (not humans first), replacing contract-less diffs/LSP/git with a contract-driven, proof-obligation-checked core, inspired by Anthropic's Rattle (anthropics/rattle) methodology.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
iCode is a from-scratch IDE whose primary user is an autonomous coding
agent, with a human reviewer as a first-class but secondary consumer. It
starts from a detailed research survey (`researcg.md` in the project root)
of seven structural bottlenecks that make today's IDEs (VS Code forks,
JetBrains, terminal harnesses) hostile to agents: human-shaped edit/search
interfaces, stateful single-user LSP, GUI-only debuggers, single-workspace
concurrency assumptions, Git's blocking/destructive model, extension APIs
with no real sandboxing, and flat diff-based review. iCode's differentiator
is applying Rattle's contract-driven verification methodology (formal
IR + requires/ensures contracts + a backend that must prove semantics
preserved before trusting output) to agent *edits* rather than to compiled
code — see [[contract-driven-architecture]].

## Current state
Pre-code. Research and architecture decided; no implementation started.
See `decisions/contract-driven-architecture.md` for the core architecture
decision and `architecture/phased-build-plan.md` for the build sequence.
Language/stack choice (Rust core + JSON-RPC compatibility shim) is decided,
not yet validated against a prototype.

## Map
- `architecture/` — system architecture (layered design, language/stack
  choice, phased build plan).
- `decisions/` — why it's built this way: the Rattle-methodology mapping,
  and why Rust was chosen over alternatives.
- `implementation/` — empty so far; fill in once code exists.
- `prompts/significant-tasks.md` — the prompt that produced the initial
  architecture mapping, kept because it's non-obvious and expensive to
  re-derive.
- `change-history/` — not yet needed; nothing to re-derive from git history
  yet since there is no code.

## Known gaps / don't trust this for
- Everything here is pre-implementation design. Treat it as the starting
  hypothesis, not validated fact — especially the Rust/UI-framework choice,
  which hasn't been prototyped yet.
- `researcg.md`'s market/tool landscape (Grok Build, Devin Desktop,
  Antigravity, etc.) is a late-2026 snapshot and will go stale; verify
  current tool state before citing it as current.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `iCode-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `iCode-`.
