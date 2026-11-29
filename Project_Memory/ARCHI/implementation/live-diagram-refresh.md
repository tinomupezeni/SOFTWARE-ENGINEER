# Live diagram refresh (`src/extension.ts::showGraph`)

Before 2026-11-29, `showGraph()` rendered a single point-in-time snapshot:
the panel's `currentGraph`/`dataGraph`/`componentGraph`/`diagnostics`
were set once from whatever the triggering command computed, and only
changed again in response to a webview message (add/remove node, etc.) —
never from the underlying source files changing on disk. Fixing (or
introducing) something the scanner flags — e.g. one of the Django
model-resolver cases in [[model-resolver-django-specifics]] — required
re-running "Archi: Analyze Workspace" or reloading the window to see it
reflected.

## How it works now
- `showGraph()` takes a new `enableLiveRefresh` flag (last positional
  param). Only set `true` from the two call sites that represent a real
  workspace scan: `archi.analyzeWorkspace` and `archi.openLastDiagram`.
  The fixture (`archi.showFixture`) and PRD-synthesis
  (`archi.designFromPrd`) panels don't get it — there's no source
  workspace backing either of those to watch.
- `currentGraph`, `dataGraph`, and `componentGraph` (and `diagnostics`)
  were `let`-bound and renamed `current*` so a refresh can swap them in
  place; every `postMessage` call in the function now reads the
  `current*` variables rather than the original function parameters.
- A single `vscode.workspace.createFileSystemWatcher('**/{models.py,
  models/**/*.py,apps.py,settings.py,settings/**/*.py}')` is created per
  panel (not globally), disposed on `panel.onDidDispose`. It's
  deliberately scoped to just the files the Django resolver reads
  (model/app/settings files), not every `*.py` file, to keep the refresh
  focused on what it can actually explain changing.
- `onDidChange`/`onDidCreate`/`onDidDelete` all route through
  `scheduleRefresh()`, which debounces 400ms — a save can fire multiple
  FS events in quick succession (format-on-save, etc.), and the full
  re-scan isn't free.
- `runRefresh()` re-runs `analyzeComposeWorkspaces` →
  (fixture fallback via `scanWorkspace`/`makeFixture` if no Compose file)
  → `analyzeModelWorkspaces` → `analyzeComponentWorkspaces`, exactly
  mirroring the `archi.analyzeWorkspace` command body, then
  `validateGraph()`s the result before accepting it.
- **Generation guard, not just cancellation:** a monotonically
  incrementing `refreshGeneration` counter is captured at the start of
  each `runRefresh()` call; a stale run checks its captured generation
  against the live one after each `await` and bails if it's been
  superseded. This exists *in addition to* `CancellationTokenSource`
  cancellation (`activeCts`, cancelled at the start of the next run and
  on panel dispose) because the underlying analyze* functions check their
  token cooperatively between files, not instruction-by-instruction — the
  generation check is the belt to the token's suspenders for the case
  where a stale run's current analyze* call doesn't notice cancellation
  before it finishes.
- **A refresh that produces an invalid graph is discarded silently** —
  e.g. a file mid-edit with a syntax error. The last good diagram stays
  on screen rather than flashing to an error state; the next save retries.
- Workspace-state caches (`archi.last*Graph`) are updated on every
  successful refresh too, so `archi.openLastDiagram` opened later in the
  same session reflects the latest state, not just whatever the original
  `archi.analyzeWorkspace` run produced.

## Known limitation
Component-graph routes/tasks aren't in the watched glob — a route/task
file change won't trigger a refresh even though `componentGraph` is part
of what gets re-rendered. This was a deliberate scope decision (the ask
that prompted this was specifically about Django model-resolver
diagnostics disappearing live); broaden the watcher if route/task-level
live refresh is ever requested too.

## Related
- [[model-resolver-django-specifics]] — the diagnostics this refresh
  makes visible live.
