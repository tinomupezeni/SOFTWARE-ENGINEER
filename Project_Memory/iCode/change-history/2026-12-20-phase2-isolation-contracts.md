# 2026-12-20 — Phase 2: capability-scoped isolation contracts built and verified

Added `src/manifest.rs` to the `icode` crate: a `CapabilityManifest`
per task (allowed path prefixes, ports, env vars, reserved migration
identifiers), a pre-flight `conflicts(a, b)` check across all four
dimensions, and `engine::apply_scoped`, which rejects an op outside a
task's manifest paths before any Phase 0 edit contract even runs.

Verified with three example manifests
(`examples/manifest_task_{a,b,c}.json`): task-a and task-b both claim
`src/billing/`, port 5432, `DATABASE_URL`, and migration `0014` —
`manifest-check` reports all four as conflicts. This is the concrete
version of the researcg.md scenario where two agents independently
create `0014_add_coupons.sql` and `0014_add_tax_rates.sql`: different
filenames, so git merges with exit 0, but the migration-number
collision is caught here before either task's sandbox even starts.
task-a and task-c (scoped to `docs/`) share nothing — reported clean.
A write from task-a targeting `docs/notes.md` (outside its manifest) was
rejected pre-contract; the identical write from task-c (in scope)
committed normally.

Explicitly scoped out of this phase, recorded as a known gap in
MAIN.md: actual OS-level sandbox enforcement (Landlock/seccomp,
automated git-worktree provisioning, microVMs). The manifest is
currently a declared claim `icode` checks, not something the OS stops a
task from violating if it ignores the tool entirely — same cooperative
trust model Phase 0/1 already operate under.
