# Scout codebase-vuln tool expansion + honest sandbox-smoke readiness

**Date:** 2026-12-26
**Project:** FRUGAL
**Type:** Feature / Architecture Decision
**Status:** Completed

## Summary
Two related pieces of work on Frugal's white-hat Scout. First, the tool
readiness badge was made honest: instead of reporting a Docker tool "ready"
whenever its image is merely pulled, the backend now actually *runs* the tool
inside the hardened sandbox (cap-drop=ALL, read-only rootfs, network=none) with a
trivial offline probe and reports whether it truly executes there. Second, Scout
gained four new real codebase-vulnerability tools — **grype** (dependency CVEs),
**checkov** (IaC misconfig), **hadolint** (Dockerfile lint) and **trufflehog**
(verified secrets) — each a Docker-sandboxed wrapper with an arsenal profile,
filling whole categories (IaC, Dockerfile, SBOM/dependency second-opinion,
structured secret detection) Scout previously had no coverage of.

## Context / Trigger
Operator request: "make the hunt real" (the readiness badge was flagged last
session as dishonest — it only checked image presence, not sandbox execution),
and "frugal is supposed to have a wide variety of real cyber tools so it can
probe a given codebase for vulnerabilities." The operator selected all four
proposed tools.

## Scope
**Included:** sandbox smoke-test primitive + API wiring + UI badge; four new
Docker tool wrappers, images, arsenal profiles, dispatch wiring, and the grype
offline-DB bootstrapper; unit + docker-marked tests; count-assertion fixups in
two existing tests.
**Excluded:** no change to the existing nine tools' scan logic; trufflehog runs
with `--no-verification` because live credential verification needs network,
which the sandbox denies by design (findings are reported as unverified
candidates); grype/checkov/etc. remain offline — their DBs/policies are cached or
bundled, never fetched at scan time.

## Method
Each new tool follows the established `tools/<id>/scan.py` contract: run under
`sandbox.runner.run_docker_tool` with `--network=none`, a read-only mount at
`/target`, `CAP_ADD=("DAC_READ_SEARCH",)` (so root under cap-drop=ALL can still
read 0600 files), parse the tool's JSON, and emit `ALERT: [tool:kind:SEV:id]
target — detail` lines the probe loop already understands. Each was verified
end-to-end against a purpose-built fixture (vulnerable Dockerfile, open-SG
Terraform, planted private key + AWS creds, old Django lockfile) and then through
the real probe pipeline against the authorized `hbcaClassroom` codebase.

## Decisions & Findings
- **Readiness honesty is a tri-state, not a boolean.** `smoke_status` is now
  `native` / `verified` / `failed` / `present` / `unavailable`. "present" (image
  pulled, not yet sandbox-run) is deliberately *not* called "ready" — only a
  passing smoke test flips a tool to "verified". The expensive smoke run is
  opt-in (`/tools?smoke=true` or `POST /tools/{id}/smoke`) and cached 15 min, so
  it never slows the cheap page-load listing.
- **Two real image-integration bugs surfaced and were fixed during the build**
  (both would have shipped as silent "tool runs 0 findings / errors"):
  - *hadolint* image has **no ENTRYPOINT** (`Cmd=[/bin/hadolint -]`), so an argv
    of `["--format", ...]` exits 127 ("executable not found"). Fixed by leading
    every hadolint argv — smoke command and scan — with the `hadolint` binary.
  - *grype* image's entrypoint **is** `/grype`, so the DB bootstrapper's
    `--entrypoint grype` override resolved to a non-existent PATH binary (127)
    and the DB never downloaded; the scan then failed "no DB". Fixed by dropping
    the override and passing `db update` as args to the default entrypoint.
- **grype needs a one-time DB bootstrap** (`tools/grype/update_db.py`, an
  operator action that uses the network) into the `frugal-grype-cache` volume,
  exactly mirroring `nuclei/update_templates.py`. After that every scan is
  offline. grype is a deliberate *second opinion* alongside trivy: different
  matcher, different DB — on the fixture it flagged Django 2.2.0 CVEs trivy's
  severity filter can miss.
- **Codebase scans keep the generous budget.** The four new tool_ids were added
  to the long-timeout dispatch branch (240s; hadolint 120s) — a filesystem scan
  has no remote victim to rate-limit, so it is not held to the 60s low-and-slow
  network clamp.

## Changes Made
- `sandbox/runner.py`: new `SmokeResult` + `smoke_test()` (runs an offline
  version/help probe under the full hardened contract, `HOME=/tmp`); re-exported
  via `tools/docker_runner.py`.
- `tools/registry.py`: four new `SecurityTool` entries + images +
  `DOCKER_TOOL_SMOKE` map + `smoke_command()`.
- `tools/{grype,checkov,hadolint,trufflehog}/scan.py` (+ `grype/update_db.py`).
- `arsenal/default/profiles/repo-{grype-deps,checkov-iac,hadolint-dockerfile,trufflehog-secrets}.json`.
- `prober/adversarial_runner.py`: new tool_ids routed to the long-timeout branch.
- `api/scout.py`: `_run_smoke()` + smoke cache; `/tools` now carries
  `smoke_status`/`smoke`; `smoke=true` runs all; new `POST /tools/{id}/smoke`.
- `web/`: `ToolsView` tri-state badge, per-tool "verify in sandbox" + "Verify all
  in sandbox", "Sandbox-verified" metric; `types.ts`/`api.ts` updated.
- Tests: new `tests/test_new_codebase_tools_and_smoke.py` (20 unit + 4
  docker-marked); updated hard-coded tool counts in `test_tools_and_scan.py` and
  `test_tools_catalog_and_hunt.py`.

## Verification
- 166 non-docker tests pass in the project venv; frontend `tsc --noEmit` clean.
- Sandbox smoke (docker-marked) passes for all four images — e.g. hadolint
  `verified` in ~1.3s via `POST /api/scout/tools/hadolint/smoke` on the live API.
- Fixture end-to-end: checkov found the open-SG/unencrypted-S3/Dockerfile
  misconfigs; hadolint found 8 Dockerfile issues; grype found Django 2.2.0 CVEs;
  trufflehog found the planted private key + AWS creds (correctly ignoring the
  canonical `AKIAIOSFODNN7EXAMPLE` test key).
- Real pipeline: `repo-checkov-iac`, `repo-trufflehog-secrets` ran `ok=True`
  through `execute_arsenal_item` against authorized `hbcaClassroom`.

## Follow-ups / Deferred
- grype's DB bootstrap is a manual operator step; a first-run UX prompt in the UI
  (like the nuclei-templates hint) would be nice.
- trufflehog verification stays off under the network=none sandbox; a future
  opt-in "verify this one finding" path could run a single scoped, network-gated
  check.

## References
- Bug: `Backend_and_API/FRUGAL-2026-12-26-tool-readiness-badge-image-presence-only.md`
- Prior: `reports/FRUGAL-2026-12-26-nuclei-template-sharding.md`
- Key files: `sandbox/runner.py`, `tools/registry.py`, `api/scout.py`,
  `web/src/views/ToolsView.tsx`

---

**Completed By:** Claude (Opus 4.8) with operator tinomupezeni
**Duration:** ~1 session
