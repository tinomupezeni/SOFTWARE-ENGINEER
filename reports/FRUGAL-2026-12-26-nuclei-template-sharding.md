# FRUGAL — Nuclei template sharding for continuous low-and-slow web coverage

**Date:** 2026-12-26
**Project:** FRUGAL
**Type:** Engineering decision + implementation

## Context / Trigger
After nuclei was made to run at all (see `Backend_and_API/FRUGAL-2026-12-26-nuclei-readonly-config-dir.md`), a single pass covered only a tiny fraction of its templates: at the profiles' 2 req/s over a ~35-45s budget, ~80-100 requests fire out of 1,488-12,273 planned, and nuclei has no resume, so every revisit re-ran the same prefix. A nuclei pass that found nothing meant almost nothing. The operator chose splitting templates across passes over raising rate/time limits, to avoid more load on live sites.

## Decision
Split the template corpus into `config.NUCLEI_SHARD_COUNT` (currently 300) stride shards (`NR % M`), each ~48 templates — small enough that one shard **completes** within a low-and-slow pass. Each nuclei pass runs the next shard; a continuous hunt sweeps the whole corpus across passes at unchanged per-pass load. Striding spreads every category (headers, CVEs, exposures, ...) evenly across shards, so each pass still touches all categories.

Shard size is the load-bearing choice: a shard must *complete* in the budget, otherwise passes re-cover the same prefix forever. Measured against a responsive local server, a 48-template shard completes in 13-28s (vs. 609-template shards, which all timed out at 40s with 0 findings).

## Method / Changes
- `tools/nuclei/update_templates.py::_build_shards` writes `{VOLUME_DIR}/shards/of-300/NN.txt` (absolute template paths) into the read-mostly templates volume at provisioning time.
- `tools/nuclei/scan.py`: `shard_templates_path()` + `--shard-index`; `-t` points at one shard file; `-tags`/`-severity`/`-etags` still filter within it.
- `orchestrator/probe_loop.py`: a dedicated `nuclei_shard_cursor` advances **only** when a nuclei item is selected, so coverage is sequential and complete regardless of how many other tools rotate (avoids a gcd-with-rotation-period gap).
- `prober/adversarial_runner.py`: forwards `angle["shard_index"]` to the nuclei subprocess.

## Verification
- 24- then 300-shard files built via the real script; shards disjoint, absolute paths.
- Live, via the running API: `web-nuclei-exposures-and-cves` shard 0 against the authorized `https://hbca.tech` completed in ~25s, non-destructive, no timeout.
- Sandboxed shard 264 (contains the git-config exposure template) reported a planted `/.git/config` on a local server in 13s.
- `tests/test_probe_loop_and_cli.py::test_nuclei_pass_advances_shard_cursor_sequentially`, `tests/test_security_report_and_nuclei.py` shard unit + `@pytest.mark.docker` completion test (shard < 150 templates). 125 fast tests + docker nuclei test pass.

## Follow-ups
- Full web-template sweep now takes ~300 nuclei passes (hours in a continuous hunt) — inherent to low-and-slow; acceptable for a background hunt, worth surfacing in the UI.
- A shard that still times out on a slow target drops its tail (cursor advances anyway); templates near the end of a slow shard may be under-covered. Randomising within-shard order per cycle would even this out.
- The `web-katana-to-nuclei` chain step does not yet shard (only the two nuclei profiles do).

## Related
- Bug entries: `Backend_and_API/FRUGAL-2026-12-26-nuclei-readonly-config-dir.md`, `-nuclei-time-budget-covers-fraction.md`.
