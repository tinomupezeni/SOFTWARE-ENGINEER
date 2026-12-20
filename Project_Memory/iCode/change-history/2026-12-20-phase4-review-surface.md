# 2026-12-20 — Phase 4: review surface built and verified

Added `src/review.rs` to the `icode` crate: `icode review <op.json>
[--manifest ...]` produces a `ReviewRecord` — the file, a human-readable
op summary, which contracts discharged, which failed and why, the
edit's blast radius (other supplied tasks' capability manifests that
also claim this file), and the verdict `apply` would reach
(`would_commit`/`would_reject`). This is the direct replacement for a
flat `+/-` diff described in
`decisions/contract-driven-architecture.md`'s "review-first,
contract-driven human loop" primitive.

Refactored `engine::check`/`engine::apply` to share a new
`engine::evaluate` (returns both passed contracts and violations), so
`review` is guaranteed to see the same evidence `apply` actually used,
not a parallel copy of the contract-checking loop that could drift from
it over time.

Verified: reviewing the Phase 0 signature-breaking op shows
`discharged: [syntax_valid]` and `violations: [signature_unchanged]`
with its full reason string — a reviewer sees *why* without needing to
diff the file themselves. Reviewing a benign op against two other
tasks' manifests (one scoped to `src/billing/`, one to `examples/`)
correctly reports an empty blast radius against the first and
`["task-d-examples-cleanup"]` against the second.

Stated limit, recorded in both README.md and MAIN.md: blast radius is
only as complete as the manifests passed on the command line. There is
no central registry of active tasks' manifests yet, so an empty blast
radius here means "nothing *given* overlaps," not "provably safe."
