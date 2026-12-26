# Tool readiness badge reported "ready" from image presence alone

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development (local-first operator tool)
**Severity:** Medium
**Status:** Resolved

## Summary
Scout's `/api/scout/tools` catalog marked a Docker tool `available: true` / badge
"ready" whenever `docker image inspect` succeeded — i.e. whenever the image was
pulled. It never confirmed the tool could actually *run* inside Frugal's hardened
sandbox (`--cap-drop=ALL`, `--read-only` rootfs, `--network=none`). A pulled-but-
broken image (changed entrypoint, needs a writable rootfs, wrong arch, corrupt
layers) was indistinguishable from a working one until an operator fired a real
scan and it failed.

## Symptoms
- A tool showed a green "ready" badge but failed at first real use.
- Concretely exposed while adding new tools: the **hadolint** image has no
  ENTRYPOINT, so any argv not led by the `hadolint` binary exits 127 — yet the
  image inspects fine and would have badged "ready".

## Root Cause
Readiness was a boolean derived from `sandbox_runner.image_available(image)`,
which only runs `docker image inspect`. That proves the image's layers exist
locally; it proves nothing about execution under the sandbox contract.

## Resolution
Added a real smoke test and made readiness a tri-state.
- `sandbox/runner.py::smoke_test()` runs a trivial offline invocation
  (`--version`/help) under the exact hardened contract and reports pass/fail +
  duration. `HOME=/tmp` keeps version probes off the read-only rootfs.
- `tools/registry.py::DOCKER_TOOL_SMOKE` defines each tool's offline probe argv;
  `smoke_command()` exposes it.
- `api/scout.py`: `/tools` entries now carry `smoke_status`
  (`native`/`verified`/`failed`/`present`/`unavailable`) and a `smoke` detail
  object. Running the smoke test is opt-in (`/tools?smoke=true`, or
  `POST /tools/{id}/smoke`) and cached 15 min so the cheap listing stays fast.
  "present" (pulled but unverified) is deliberately no longer called "ready".
- `web/ToolsView.tsx`: tri-state badge + per-tool "verify in sandbox" and a bulk
  "Verify all in sandbox"; a "Sandbox-verified / present" metric.

## Verification
- `POST /api/scout/tools/hadolint/smoke` → `verified`, ~1.3s, banner "Haskell
  Dockerfile Linter 2.17.0" on the live API.
- Unit tests assert `smoke_status == "present"` for a pulled-but-unverified image
  and `"native"` for native tools; docker-marked tests assert all tools smoke
  `ok`.

## Prevention
Any future Docker tool must declare a `DOCKER_TOOL_SMOKE` entry; the readiness
badge now reflects execution-in-sandbox, so a broken image can never again pass
as "ready" without being run.

## References
- Report: `reports/FRUGAL-2026-12-26-codebase-vuln-tools-and-sandbox-smoke-readiness.md`
- Files: `sandbox/runner.py`, `tools/registry.py`, `api/scout.py`,
  `web/src/views/ToolsView.tsx`
