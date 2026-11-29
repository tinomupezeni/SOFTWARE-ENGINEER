# ARCHI — Memory Index

**Last updated:** 2026-11-29
**Project repo:** /home/shadowe/Projects/Archi
**One-line what-it-is:** A VS Code extension ("Archi") that extracts source-backed architecture and data-model diagrams from a codebase (Django/SQLAlchemy models, services, routes, tasks) and offers PRD-to-diagram synthesis, drift detection, and AI architecture critique.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
Archi (publisher `tinomupezeni`, repo `ArchiTino`) is a TypeScript VS Code
extension that statically scans a workspace's source (Python
Django/SQLAlchemy models today) to build an "evidence graph" of
services, databases, tables, and their relationships — then renders it as
an interactive diagram with source-linked evidence for every node/edge.
It also supports synthesizing an architecture from a PRD, running health/
security critiques on a topology, and scaffolding Docker Compose/ADRs.
Unlike a tool purpose-built around one stack, its model scanner is meant
to work across arbitrary Django (and SQLAlchemy) projects it has never
seen before — which means it has to re-derive things Django itself knows
dynamically (app labels, `AUTH_USER_MODEL`, contrib models) using static
heuristics, since it has no real Python/Django runtime to introspect.

## Current state
- **Core scanner:** `src/pythonModels.ts` (`analyzePythonModels`) parses
  Python source with `@lezer/python` and builds Django/SQLAlchemy model
  nodes + FK/M2M/relationship edges into an `EvidenceGraph`
  (`src/graph.ts`). `src/modelWorkspace.ts`
  (`analyzeModelWorkspaces`) is the VS Code-facing layer: it globs
  `**/models.py` across workspace folders, maps files to their owning
  "service" via `ownerFor()`, and feeds everything into the pure scanner.
- **Recently fixed (2026-11-29):** three resolver gaps that produced
  widespread false-positive "unresolved target" diagnostics when run
  against a real external project (SWAP-O-SELL) — see
  [[ARCHI-2026-11-29-django-model-target-resolver-false-positives]] and
  [[model-resolver-django-specifics]]. Fixed: `settings.AUTH_USER_MODEL`
  resolution (was 3 hardcoded settings paths, now a glob), Django contrib
  models (`ContentType`, `auth.Group`, `auth.Permission`, etc. — were not
  recognized at all, now resolve to lazily-created synthetic nodes), and
  cross-app target resolution when a Django app's `AppConfig.label`
  differs from its folder name (now reads `apps.py` instead of guessing
  from the path).
- **Test suite:** `npm test` builds (`tsc`) then runs the Node test
  runner across `dist/test/*.test.js` + `test/webview.test.cjs` — 46
  tests as of this session, all passing.
- **Added (2026-11-29):** live diagram refresh — the panel opened by
  `archi.analyzeWorkspace` or `archi.openLastDiagram` now watches
  `**/{models.py,models/**/*.py,apps.py,settings.py,settings/**/*.py}`
  and re-runs the same compose/model/component analysis on change
  (debounced 400ms, generation-guarded against overlapping runs),
  pushing a fresh `graph` message straight to the open panel. Fixing a
  diagnostic (or breaking one) now shows up live without re-running the
  command or reloading the window. See [[live-diagram-refresh]].
- **Not yet explored by this memory set:** the PRD-synthesis, health/
  security critique, drift-detection, and scaffolding features; the
  webview/diagram rendering layer beyond what the test names above imply;
  SQLAlchemy-specific edge cases beyond what the existing tests cover.

## Map
- `architecture/` — what the system looks like now (components, data flow,
  boundaries). Not yet populated beyond this session's narrow scope —
  only the model-resolver piece has been examined in depth so far.
- `decisions/` — **why** it's built this way, where "why" isn't visible
  from reading the code. Not yet populated.
- `implementation/` — notes on specific non-obvious mechanisms. See
  `model-resolver-django-specifics.md`.
- `prompts/significant-tasks.md` — prompts that produced non-obvious
  architectural output worth reusing or referencing.
- `change-history/` — dated entries, one per session/change that altered
  architecture or decisions.

## Known gaps / don't trust this for
- This memory set was created from scratch on 2026-11-29, covering only
  the Django model-resolution subsystem investigated this session.
  Everything else about Archi (PRD synthesis, critiques, drift detection,
  scaffolding, the webview UI) is undocumented here — read the source or
  `README.md` directly for those, don't assume gaps in this memory mean
  those features don't exist.
- SQLAlchemy-side resolution (table-name-based, in the same
  `analyzePythonModels` function) was not touched or re-examined this
  session beyond what the pre-existing tests already covered.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `ARCHI-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `ARCHI-`
  (none yet as of this session).
