# `refreshAccessToken()` Signs Users Out on Transient 5xx/429 & Unpadded `atob()` in `secondsLeft()`

**Date:** 2026-12-16
**Project:** HBCA
**Environment:** Development (PR #24 / `experimental`)
**Severity:** High
**Status:** Resolved

## Summary
In PR #24 (`frontend/src/api/client.ts:47-72`), `refreshAccessToken()` was updated so losing network signal no longer signs a pupil out of a shared phone, but the guard checked `if (axios.isAxiosError(err) && err.response) clear()`. Any HTTP error response — including a 502/503/504 during a 2-second Caddy/blue-green deploy cutover, a 500, or a 429 rate-limit — still cleared the session and signed every active pupil out. In addition, `secondsLeft()` passed unpadded base64url JWT payloads directly to `atob()`, which throws `InvalidCharacterError` on older Android WebViews (a primary target hardware tier for HBCA), causing `ensureFreshToken()` to refresh on every reconnect.

## Symptoms
- A transient 502/503/504 during a blue/green cutover or brief overload triggers `clear()` in `refreshAccessToken()`, signing active pupils out despite the comment stating "Only a refusal ends the session."
- Older Android WebViews throwing on unpadded `atob()` cause `secondsLeft()` to return `0`, triggering unnecessary token refreshes on every `ensureFreshToken()` call.

## Environment Details
- **Server/Host:** Local dev / PR #24 (`restk-solutions/hbcaClassroom#24`)
- **Services Affected:** `frontend` (`src/api/client.ts`, `useMeSocket.ts`, `useMeetingSocket.ts`)
- **Related Components:** `frontend/src/api/client.ts`
- **Time First Observed:** 2026-12-16 during PR #24 code review

## Investigation Steps

### 1. Initial Diagnosis
Audited PR #24's WebSocket reconnect and token-refresh changes in `frontend/src/api/client.ts`, `useMeSocket.ts`, and `useMeetingSocket.ts` under Guide 24 (Reliability & Failure Handling).

### 2. Root Cause Analysis
`client.ts:52` treated any non-empty `err.response` as an authentication refusal:
```ts
if (axios.isAxiosError(err) && err.response) clear()
```
And `client.ts:67` decoded base64url without padding:
```ts
const payload = JSON.parse(atob(token.split('.')[1].replace(/-/g, '+').replace(/_/g, '/')))
```

### 3. Key Findings
- HTTP 500/502/503/504 and 429 all populate `err.response` in Axios.
- Only `401` and `403` indicate the refresh token was actually refused by the server.
- JWT payloads omit `=` base64 padding by spec (RFC 7515); padding to a multiple of 4 is required for strict `atob()` implementations.

## Root Cause
Overly broad `err.response` check in `refreshAccessToken()` and missing base64 padding in `secondsLeft()`.

## Prevention / Rule
**Guardrail:** Auth-session clearing on token refresh failure must gate exclusively on explicit refusal statuses (`status === 401 || status === 403`), never on truthy `err.response`; base64url decoding via `atob()` must always pad to length `% 4 === 0`.

This prevents routine blue/green cutovers or transient 5xx/429 responses from mass-signing out students on shared school phones, and keeps JWT expiry parsing reliable on low-end Android WebViews.

## Solution

### Immediate Fix
Updated `frontend/src/api/client.ts`:
- Changed `refreshAccessToken()` to call `clear()` only when `status === 401 || status === 403`.
- Padded the base64url payload segment before `atob()` in `secondsLeft()`.

### Long-term Fix
Add a frontend unit test for `refreshAccessToken` (503 keeps session, 401 clears session) when a frontend unit-test runner is added.

## Prevention
- [x] Code changes required (`frontend/src/api/client.ts`)

## Related Issues
- PR #24 review report: `reports/HBCA-2026-12-16-code-review-pr24.md`

## References
- `restk-solutions/hbcaClassroom` PR #24

---

**Resolved By:** Antigravity (PR #24 code review)
**Time to Resolution:** 10 minutes
