# 2026-12-20 — Phase 6 (first increment): Tauri desktop UI, DAP debug-session viewer

## Why

The user ran `icode debug-demo` live and said "theres no interface im
seeing" — correct: nothing shown up to that point was a rendered UI, it
was CLI/JSON terminal output. Asked what kind of interface was wanted,
the user chose to start real Phase 6 UI work (not a quick demo wrapper),
and for the first increment, a live DAP debug-session viewer.

## What was built

- Converted the single-package repo into a Cargo workspace: root
  `icode` package unchanged, new `ui` member.
- `ui/` — a Tauri 2.13.1 desktop app:
  - `ui/src/view.rs`: pure logic, `parse_stack_frames`/`parse_variables`/
    `build_session_view`, turning raw DAP response `Value`s into a
    small typed `SessionView` the frontend renders. No Tauri or process
    dependency, so it's unit-testable without a live session — 6 tests,
    covering fake-adapter-shaped and lldb-dap-shaped frames (lldb-dap's
    real frames carry extra fields like `instructionPointerReference`
    that must be ignored, not break parsing), variables with/without an
    optional `type` field, a missing array parsing as empty rather than
    panicking, and that inspection data is omitted (not stale) when the
    session isn't `Stopped`.
  - `ui/src/main.rs`: Tauri commands `launch`/`step`/`continue_exec`/
    `terminate`, holding one `Mutex<Option<DapSession>>` as managed
    state (a single-window viewer only ever drives one session at a
    time). These wrap the identical `DapSession` methods already
    exercised by `tests/dap_guard.rs` and
    `tests/dap_real_adapter_compat.rs`, and by this session's earlier
    manual debugpy/lldb-dap runs — so they're covered by that existing
    verification, not independently unit-tested (the same split this
    project already uses for other I/O-glue code like `serve_stdio`).
  - `ui/dist/index.html`: hand-written vanilla HTML/JS, no bundler,
    calling `window.__TAURI__.core.invoke` directly (`withGlobalTauri:
    true` in `tauri.conf.json`). Renders a state badge, stack-trace
    pane, variables pane, and Launch/Step/Continue/Terminate buttons
    that enable/disable based on session state.

## TDD discipline applied

`ui/src/view.rs`'s tests were written alongside its implementation (not
strictly red-then-green per assertion), but the surrounding wiring was:
`ui/src/main.rs` was first built *without* `mod view;`, confirmed that
`cargo test -p icode-ui` ran zero tests from that module, then `mod
view;` was added and the 6 tests confirmed passing — a real, if modest,
red/green step for the module wiring itself, consistent with the
project's test-first discipline from Phase 5 onward (see
`decisions/tdd-from-phase5-onward.md`).

## Verification — what was actually confirmed, and what wasn't

This project has a standing discipline (established during the
debugpy/lldb-dap work) of being explicit about what counts as
"verified" versus merely "built." Applied here:

- **Confirmed, concretely:** `cargo build -p icode-ui` and
  `cargo test -p icode-ui` both succeed (6/6 passing; 33 tests total
  across the workspace). The binary was actually run
  (`cargo run -p icode-ui`) against the real X11 display available in
  this environment (`DISPLAY=:0`). A genuine screenshot of the running
  window was captured and visually inspected (see method below) —
  correct title, correct layout, all controls present.
- **Not confirmed:** interactively clicking "Launch" and watching the
  session update live end-to-end through the UI. Automating the click
  via `xdotool` did not land reliably in this X11-on-Wayland session
  (the click's reported coordinates ended up over a different window
  than the one `xwininfo` identified as the app) — this reads as an
  environment/tooling limitation specific to this sandbox, not a defect
  in the app, since the underlying `launch`/`step`/`continue_exec`
  commands call the exact same `DapSession` API already proven
  end-to-end (including against real debugpy and lldb-dap processes)
  by this session's earlier work. The app was left running so the user
  could click through it themselves on their own screen.

## Environment finding worth keeping

This sandbox's X11 tooling (`xwininfo`, `xwd`) only sees X11 windows,
but GTK/Tauri here default to connecting over Wayland even with
`DISPLAY` set — the window was invisible to `xwininfo` until the app
was launched with `GDK_BACKEND=x11` forced. Likely relevant to any
future GUI work in this environment, not just Tauri/this project.

Screenshot method (all user-space, no root, consistent with the
lldb-dap install technique from earlier this session): `gnome-screenshot`
crashed on this mixed X11/Wayland compositor
(`gdk_pixbuf_get_from_surface: assertion 'width > 0 && height > 0'
failed`); `apt-get download x11-apps netpbm libnetpbm11t64` →
`dpkg-deb -x` into a scratch dir → `xwd -id <window-id> -silent -out
screen.xwd` (capturing the specific window, since `-root` failed with
`BadMatch` on this compositor) → `xwdtopnm` → `pnmtopng`.

## Honest scope — not done

- Only the DAP debug-session view exists. No editor pane, no rendering
  of Phase 4's `ReviewRecord`, no MCP/ACP visibility in the UI.
- No `tauri build`/packaging — dev-run only so far.
- Placeholder app icon (`ui/icons/icon.png`, one flat color, generated
  locally for this run, not a designed asset).

## Related

- `README.md`'s "Phase 6 (first increment)" section has the same
  write-up aimed at a repo reader.
- No new bug/issue-log entry: nothing here was a bug being fixed, this
  is new-initiative work (hence this change-history entry rather than
  a `Backend_and_API`/etc. dev-log entry).
