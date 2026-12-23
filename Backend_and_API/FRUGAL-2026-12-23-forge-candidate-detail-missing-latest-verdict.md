# Forge API: single-candidate endpoint dropped `latest_verdict`, drawer showed "no verdict" for evaluated candidates

**Date:** 2026-12-23
**Project:** Frugal
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
During the Phase 4 Forge web UI screenshot review, opening a candidate's
diff drawer (`CAND-LLM-e5d8c8a2`) showed "No IEM verdict yet for this
candidate," even though the candidate list immediately behind it, in the
same screenshot, correctly showed that candidate badged `approved for
review`. The two endpoints disagreed about the same fact.

## Symptoms
- `GET /api/forge/candidates` (list) → candidate annotated with
  `latest_verdict: {verdict_id, verdict}`.
- `GET /api/forge/candidates/{id}` (detail, used by the diff drawer) →
  candidate object with no `latest_verdict` key at all.
- Frontend (`CandidateDrawer.tsx`) reads `data.candidate.latest_verdict`
  to decide whether to fetch and render the IEM Scorecard; with it
  missing, the scorecard and approve/deploy actions silently never
  rendered for any candidate opened via the drawer, even fully approved
  ones.

## Environment Details
- **Server/Host:** local dev (`uvicorn api.main:app`)
- **Services Affected:** `api/forge.py` (`list_candidates`, `get_candidate_diff`)
- **Related Components:** `web/src/components/CandidateDrawer.tsx`, IEM Scorecard, Approve/Deploy controls
- **Time First Observed:** 2026-12-23, Phase 4 headless-Chromium screenshot review

## Investigation Steps

### 1. Initial Diagnosis
Screenshot of the candidate list showed the badge; the immediately
following screenshot of that same candidate's drawer showed "no verdict."
Since both ultimately read the same `candidate.json` + `VERDICT-*.json`
files, this meant the two route handlers computed the annotation
differently rather than reading different ground truth.

### 2. Root Cause Analysis
`list_candidates` built a `candidate_id -> verdict summary` map and
spread it onto each candidate: `{**cand, "latest_verdict": ...}`.
`get_candidate_diff` (the single-candidate detail route) never did this
— it returned the raw `json.loads(cand_file.read_text())` untouched.
The two routes had simply been implemented independently without a
shared helper, so the annotation logic existed in exactly one of them.

### 3. Key Findings
- No shared helper existed for "look up a candidate's most recent
  verdict" — the mapping logic was inlined in `list_candidates` only.
- The verdict record itself carries no timestamp, so picking the "most
  recent" one when a candidate has been re-evaluated more than once
  relies on `VERDICT-*.json` file mtime ordering, not a field in the
  verdict JSON.

## Root Cause
Duplicated-but-not-shared annotation logic: the field frontend code
depended on was computed in only one of the two backend routes that
return candidate data.

## Prevention / Rule
**Guardrail:** When two routes return overlapping shapes of the same
underlying entity (a list view and a detail view), the computed/derived
fields — not just the raw file fields — must come from one shared
function, so a field present in one is structurally guaranteed to be
present in the other.

This closes the gap because `_verdict_by_candidate()` is now the single
place that computes the mapping; both routes call it, so they cannot
drift again without the shared function itself changing.

## Solution

### Immediate Fix
Extracted `_verdict_by_candidate()` in `api/forge.py`, called from both
`list_candidates` and `get_candidate_diff`:
```python
def _verdict_by_candidate() -> dict[str, dict]:
    verdict_by_candidate: dict[str, dict] = {}
    if not config.VERDICTS_DIR.exists():
        return verdict_by_candidate
    paths = sorted(config.VERDICTS_DIR.glob("VERDICT-*.json"), key=lambda p: p.stat().st_mtime)
    for path in paths:
        v = json.loads(path.read_text())
        verdict_by_candidate[v.get("candidate_id", "")] = {
            "verdict_id": v.get("verdict_id"),
            "verdict": v.get("verdict"),
        }
    return verdict_by_candidate
```
`get_candidate_diff` now does `cand["latest_verdict"] =
_verdict_by_candidate().get(cand.get("id", ""))` before returning.
Verified live: `GET /api/forge/candidates/CAND-LLM-e5d8c8a2` now returns
`latest_verdict: {"verdict_id": "VERDICT-09aa0ba37935", "verdict":
"approved_for_human_review"}`, matching the list endpoint; re-screenshot
of the drawer confirmed the IEM Scorecard and Deploy action now render.

### Long-term Fix
None further needed — the shared helper is the fix.

## Prevention
- [x] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry
- [x] Code changes required — done, see Immediate Fix

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase4-forge-web-ui.md`

## References
- `api/forge.py`
- `web/src/components/CandidateDrawer.tsx`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** ~10 minutes, caught during pre-ship screenshot review.
