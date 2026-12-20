# Decision: Contract-driven architecture, modeled on Rattle

**Date:** 2026-12-20

## Context
Anthropic's Rattle (github.com/anthropics/rattle) verifies code end-to-end
by: (1) giving MIR formal semantics, (2) compiling `requires`/`ensures`
contracts into proof obligations over that MIR, (3) requiring each backend
(MIR → x86) to prove it preserves semantics before its output is trusted.
The bet behind Rattle is that formal verification matters more as LLMs
write more code.

iCode's research survey (`researcg.md`) independently identified that the
actual damage from agent-hostile IDEs clusters around *trust*: silent
partial-edit failures, stale/untrusted index data, semantic (not textual)
merge conflicts, uncontrolled capability/blast-radius, and diffs that hide
provenance from reviewers. These are all "an artifact was trusted without
being checked" failures — the same shape of problem Rattle solves for
compiled code.

## Decision
Don't attempt full formal verification of arbitrary application code (not
tractable at agent-IDE scope). Instead, apply Rattle's *methodology* —
formal IR + contracts + a verifying backend — to the **agent's edit/action
stream**, not to the code being edited:

| Rattle layer | iCode equivalent |
|---|---|
| MIR w/ formal semantics | Structured edit IR: every agent action (AST edit, file write, shell exec, migration) normalized to a typed operation, not raw text diffs |
| `requires`/`ensures` contracts | Task contracts: machine-checkable pre/post-conditions per edit (signatures unchanged, imports resolved, lints pass, migration numbers unique, capability manifest respected) |
| Verified backend | Verified apply layer: edits only commit to disk/git after their contract's obligations are discharged, not after a "tests passed" heuristic |
| Trusted bootstrap/frontend boundary | Explicit trust boundary at the surface-agent → edit-IR translator — the one place not fully verified, so it gets sandboxing instead of proof |

This gives each of the five fixes `researcg.md` calls for a concrete
contract-based mechanism instead of a bespoke heuristic:
1. **Dual-regime editing** — pre/post-condition check before disk commit,
   not after (kills "applied 0 of N edits" silent failure).
2. **Tiered intelligence** — index results carry a freshness contract
   (`indexed_at >= last_mutation`); stale data is a typed failure, not a
   silent null.
3. **Multi-dimensional isolation** — each task gets a capability manifest
   (ports/env/paths/DB schemas); cross-task manifest intersection is the
   conflict detector, stronger than git's line-level merge.
4. **Operation-logged VCS** — jj-style op log, but auto-merge requires a
   non-interference proof over the IR-level contracts of both branches,
   not just absence of textual overlap.
5. **Review-first human loop** — reviewer sees the contract plus its
   discharge evidence (what was proven vs. only tested vs. unverified),
   not a flat diff.

## Alternatives considered
- **Full formal verification of application code** (true Rattle-for-apps):
  rejected as intractable for arbitrary app logic at IDE scope; Rattle
  itself only reaches this for narrow, chosen targets (zlib, a ray
  tracer) after heavy investment.
- **Pure heuristic/test-based trust** (status quo: "tests pass" ⇒ trust):
  rejected — this is exactly the failure mode `researcg.md` documents
  (7.2–8.4% of SWE-bench "plausible" patches are functionally wrong even
  when tests pass).
- **Bolt a verification layer onto an existing IDE** (VS Code fork): keep
  VS Code's LSP/DAP/extension protocols as a *compatibility shim* only;
  see [[rust-core-language-choice]] for why the control plane is not VS
  Code's extension host.

## Consequences
- The hardest new component is the edit-IR + contract engine — nothing
  like it exists off the shelf; most other pieces (tree-sitter, LSP/DAP
  clients, sandboxing primitives) can be reused via the compatibility
  shim.
- Contract strictness is a dial: early phases can ship with thin contracts
  (lint/type-check level) and deepen them over time, rather than needing
  full proofs on day one.
- Every "trust this without checking" shortcut from here on is a red flag
  against this decision — if a future session is tempted to skip contract
  discharge for convenience, that's the signal this doc exists to catch.
