# WebSocket rate limiter skipped entirely for malformed (non-JSON) frames

**Date:** 2026-11-30
**Project:** HBCA (hbcaClassroom)
**Environment:** Development (found in PR review, not yet in production)
**Severity:** High
**Status:** Resolved (fix shipped in PR #14 against `experimental`, targeting PR #13)

## Summary
Both WebSocket endpoints (`/ws/me` and `/ws/meeting/{id}`) rate-limit inbound
frames with a token bucket, but the bucket was only charged *after* a frame
successfully parsed as JSON. A frame that failed to parse hit `continue`
before `bucket.take()` ever ran, so a client sending a flood of non-JSON
frames paid no rate-limit cost at all — exactly the "stuck key is a denial
of service against the student's own lesson" scenario CLAUDE.md's realtime
section was written to prevent, except the one frame type nobody metered.

## Symptoms
Not observed in production — found via a multi-agent code review of
hbcaClassroom PR #13 ("Phase 7: the learning commons") before merge,
specifically a review pass instructed to check CLAUDE.md's realtime
conventions against the new/changed WebSocket code.

## Environment Details
- **Server/Host:** N/A — caught in review, pre-merge.
- **Services Affected:** `backend/app/routers/ws.py`, both WebSocket routes.
- **Related Components:** `TokenBucket` rate limiter, realtime chat/hands/
  presence/moderation over `/ws/meeting/{id}`, personal push socket
  `/ws/me`.
- **Time First Observed:** 2026-11-30, during PR #13 review.

## Investigation Steps

### 1. Initial Diagnosis
A review agent was instructed to verify CLAUDE.md's "Rate limit every
inbound frame before dispatch" rule against the PR's realtime changes,
rather than trusting the PR description's claims.

### 2. Root Cause Analysis
Read the receive loop in both WebSocket handlers:

```python
try:
    frame = await websocket.receive_json()
except (ValueError, TypeError):
    continue
if not bucket.take():
    await websocket.close(code=4008, reason="Sending too fast")
    return
```

`continue` on a parse failure returns to the top of the loop before
`bucket.take()` is reached.

### 3. Key Findings
- Both `/ws/me` and `/ws/meeting/{id}` had the identical ordering bug.
- The comment at the `/ws/meeting/{id}` site ("A frame that is not JSON.
  Ignored rather than fatal: dropping a lesson because one frame was
  malformed is the wrong trade") shows the *drop-the-frame* decision was
  deliberate — the *skip-the-rate-limit* side effect was not.

## Root Cause
Rate limiting was placed after the parse step instead of before it, so the
one code path that's cheapest to spam (a frame that doesn't even need to be
valid) was the one path exempted from the limiter.

## Prevention / Rule
**Guardrail:** rate-limit charging must be the first statement in a
WebSocket receive loop, before any attempt to decode or interpret the
frame — never conditioned on successful parsing. Enforce this via code
review checklist for any new `receive_json`/`receive_text` loop in this
repo (the pattern will recur anywhere a new inbound socket is added, e.g.
future Classroom 2.0 lobby/personal-rooms work).

This closes the gap because the limiter can no longer be skipped by making
input invalid rather than valid — invalidity is attacker-controlled and
free to produce, so it must not be the one thing that avoids metering.

## Solution

### Immediate Fix
Reordered both loops so `bucket.take()` runs before `receive_json()`'s
`try`/`except`, so every inbound frame — parseable or not — is charged.
Fixed in PR #14 (`fix/pr13-review-findings` → `experimental`).

### Long-term Fix
Already closed by the fix above; no further follow-up planned beyond
adding a regression test for "N malformed frames close the socket with
4008" if one doesn't already exist in `test_meeting_socket.py`.

## Prevention
- [x] Code changes required (PR #14)
- [ ] Regression test for malformed-frame flooding specifically (not yet
      confirmed to exist — check `test_meeting_socket.py`)
- [ ] Documentation to update — none needed, CLAUDE.md's existing rule was
      correct; the code just didn't follow it.

## Related Issues
- Found alongside [[HBCA-2026-11-30-note-editor-stale-offline-save-closure]]
  and [[HBCA-2026-11-30-booking-n-plus-one-and-missing-indexes]] in the
  same PR #13 review pass.
- Report: `reports/HBCA-2026-11-30-pr13-learning-commons-multi-agent-review.md`

## References
- hbcaClassroom PR #13: https://github.com/restk-solutions/hbcaClassroom/pull/13
- Fix PR #14: https://github.com/restk-solutions/hbcaClassroom/pull/14
- `hbcaClassroom/CLAUDE.md`, "## Realtime (Phase 3-b)" section

---

**Resolved By:** Claude (multi-agent PR review, security-reviewer pass)
**Time to Resolution:** Same session as discovery
