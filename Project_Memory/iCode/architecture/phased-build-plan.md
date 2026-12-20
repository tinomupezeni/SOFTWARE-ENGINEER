# iCode phased build plan

Companion to `decisions/contract-driven-architecture.md` and
`decisions/rust-core-language-choice.md`. Each phase should end with
something runnable/demoable, not just design docs.

## Phase 0 — Spike: edit-IR + contract engine (no UI, no sandboxing)
Goal: prove the core idea before investing in anything else.
- Define the edit-IR: a small set of typed operations (AST node replace,
  file write, rename-symbol, shell-exec) with a serializable schema.
- Build a minimal contract language: pre/post-conditions expressible as
  predicates over the IR + a project's parse tree (start with "signature
  unchanged," "imports resolve," "lint-clean").
- Write a CLI that takes an edit-IR op + a repo, checks contracts, and
  either commits or rejects with a structured reason.
- Exit criteria: can catch at least one real failure class from
  `researcg.md` (e.g. a signature-breaking edit) that a flat diff tool
  would miss or silently apply.

## Phase 1 — Tiered code intelligence with freshness contracts
- tree-sitter-based local structural index (fast, stateless).
- LSP client (warm-started sidecar) for one language (pick the one iCode
  itself is written in — Rust — to dogfood immediately).
- Freshness contract: every index query result carries
  `indexed_at >= last_mutation`; stale results are a typed rejection, not
  a silent null/grep fallback.
- Exit criteria: an agent task can query symbols and get either a fresh
  verified result or an explicit "stale, reindexing" — never silent
  wrong data.

## Phase 2 — Capability-scoped sandboxing + isolation contracts
- Per-task capability manifest: filesystem paths, ports, env vars, DB
  schemas/migration-number ranges the task may touch.
- Sandbox backend: start with Landlock/seccomp + git worktrees; defer
  microVMs until multi-tenant/untrusted-code needs justify the cost.
- Cross-task conflict detector: manifest intersection check before two
  tasks run concurrently (catches shared-migration-number and
  shared-port collisions pre-emptively, not post-hoc at merge time).
- Exit criteria: two agent tasks can run concurrently against the same
  repo without the migration-number/port collisions `researcg.md`
  documents.

## Phase 3 — Operation-logged VCS layer + non-interference merge
- jj-style operation log wrapping the sandboxed worktrees from Phase 2
  (automatic snapshotting, atomic undo).
- Auto-merge path requires showing the two branches' edit-IR contracts
  don't semantically interfere, not just "no textual overlap" — reuse the
  Phase 0 contract engine here.
- Exit criteria: a scenario that silently merges with Git (disjoint files,
  broken shared contract) is caught and flagged by iCode instead.

## Phase 4 — Review surface: contracts + discharge evidence
- UI (or CLI report first, defer full UI) showing, per edit: the contract
  that applied, what was proven vs. only tested vs. unverified, and
  blast-radius (which other tasks' manifests it touches).
- This is the first point real human reviewers interact with the system —
  validate against actual review workflows, not just agent-side metrics.
- Exit criteria: a reviewer can tell, without reading the diff line by
  line, what was verified vs. merely tested.

## Phase 5 — Compatibility shim: DAP + external ecosystem
- DAP bridge exposed as a state-machine-guarded agent tool (launch →
  pause → inspect → step → terminate), closing the "5-15 println loops"
  gap `researcg.md` documents.
- ACP/MCP speaking so existing agents (Claude Code, etc.) and editors can
  attach to iCode's core instead of requiring a full iCode-native client
  immediately — this is what makes iCode adoptable incrementally rather
  than all-or-nothing.
- Exit criteria: an existing agent harness can drive a real debugging
  session through iCode's DAP bridge.

## Phase 6 — UI
- Deliberately last: UI is the least differentiated part of the system
  and the easiest to bolt on once the core (Phases 0-5) is trustworthy.
  Building it earlier risks optimizing for demo polish over the actual
  verification core.
- Rust-native (Tauri+Rust or GPUI-style) per
  `decisions/rust-core-language-choice.md`.

## Sequencing notes
- Phases 0-3 are the actual novel contribution; everything from Phase 4
  on is largely integration work. Don't let UI/ecosystem work start
  before Phase 0's exit criteria are met — there's nothing to show a
  reviewer or an external agent yet.
- Revisit `decisions/rust-core-language-choice.md`'s "not yet validated"
  status at the end of Phase 0.
