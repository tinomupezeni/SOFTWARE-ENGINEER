# projectflow-mcp notifications tools call the wrong API path and misreport it as a backend gap

**Date:** 2026-12-17
**Project:** ProjectFlow-MCP (client) / ProjectFlow (backend)
**Environment:** Production (`https://projectflow.thuthuka.tech/api`)
**Severity:** Medium
**Status:** Resolved

## Summary

`projectflow-mcp`'s `list_notifications`, `mark_notification_read`, and
`mark_all_notifications_read` tools were calling
`{api_base_url}/notifications/`, which 404s, and reporting this to the user
as "the ProjectFlow backend does not expose a notifications endpoint yet.
This is a backend gap, not a client-side error." That message was wrong —
the backend has had a working notifications endpoint all along, at
`/api/users/notifications/`, one path segment away from what the client
was calling.

## Symptoms

- `list_notifications` (and the two mark-read tools) always returned a
  "not available ... backend gap" message, surfaced earlier in this same
  session when asked to check for new ProjectFlow notifications.
- Every other tool in the same file that hits a `/users/...` route (e.g.
  `/users/search/`) worked correctly, which is what made the "backend gap"
  framing plausible at first glance — only the notification tools were
  broken.

## Environment Details

- **Server/Host:** `projectflow.thuthuka.tech` (production ProjectFlow API)
- **Services Affected:** `projectflow-mcp` (the PyPI package / MCP server)
  and, downstream, `projectflow-mcp-alerts` (which did not yet have a
  notifications check to be affected, added in the same session — see the
  companion report).
- **Related Components:** `src/projectflow_mcp/server.py` (client),
  `projectflow_backend/users/urls.py` + `users/views.py`'s
  `NotificationViewSet` (backend, unmodified — it was already correct).
- **Time First Observed:** 2026-12-17, while extending the alerts watcher
  to cover reminders/notifications generically.

## Investigation Steps

### 1. Initial Diagnosis
Read `src/projectflow_mcp/server.py`'s `list_notifications`/
`mark_notification_read`/`mark_all_notifications_read` and found they all
build the URL as `f"{api_base_url}/notifications/"` where `api_base_url`
already ends in `/api`.

### 2. Root Cause Analysis
```bash
grep -rn "router.register" users/urls.py
# r"notifications", NotificationViewSet, basename="user-notification"
grep -n "api/users" projectflow_backend/urls.py
# path("api/users/", include("users.urls"))
```
confirms the real, fully-qualified route is `/api/users/notifications/`,
not `/api/notifications/`. Cross-checked against a working call in the
same file (`f"{api_base_url}/users/search/"`), which already used the
correct prefix — the notifications calls were simply missing `/users`.

### 3. Key Findings
- The backend's `NotificationViewSet` (`users/views.py`) is a full
  `ModelViewSet` with list, detail PATCH (for marking read), and a
  `mark-all-read` custom action — genuinely complete, not a stub.
- No backend change was needed at all; this was purely a client bug.

## Root Cause

A one-segment URL-path mismatch introduced when the notification tools
were added to `projectflow-mcp` — written as if the route were mounted at
the API root rather than under the `users` app's own prefix, unlike every
other `users`-app endpoint in the same client file.

## Prevention / Rule

**Guardrail:** Before adding a new client-side call to a new backend route,
grep the backend's own `urls.py` chain (app `urls.py` + root `urls.py`'s
`include(...)` prefix) for the literal mounted path, rather than guessing
it from the viewset/router registration name alone — a `router.register(r"x", ...)`
line alone doesn't tell you what it's mounted under in the parent app.

## Solution

### Immediate Fix
Changed all three call sites in `src/projectflow_mcp/server.py` from
`{api_base_url}/notifications/...` to `{api_base_url}/users/notifications/...`,
and removed the now-incorrect "backend gap" explanatory text from the 404
handlers (there is no gap). Bumped the package to v0.2.3 and reinstalled it
locally via `pipx install --force .` so this machine's live MCP tools and
already-running `projectflow-alerts` systemd timer pick up the fix
immediately.

```bash
# before (wrong):
httpx.get(f"{api_base_url}/notifications/", headers=headers)
# after (correct):
httpx.get(f"{api_base_url}/users/notifications/", headers=headers)
```

### Long-term Fix
None needed beyond the fix itself — this was a one-off path typo, not a
structural issue. The package still needs a real `uv publish` to PyPI to
reach anyone using the published version rather than this machine's local
install (see `reports/PROJECTFLOW-MCP-2026-12-17-task-project-and-notification-alerts.md`
for why that publish didn't happen this session).

## Prevention
- [x] Code changes required — done
- [ ] Publish v0.2.3 to PyPI (needs the user's own token/approval, not done
      this session)
- [ ] Documentation to update: none beyond this entry and
      `Project_Memory/ProjectFlow-MCP/MAIN.md`

## Related Issues
- `reports/PROJECTFLOW-MCP-2026-12-17-task-project-and-notification-alerts.md`
  (the broader session this fix was part of)

## References
- `projectflow-mcp/src/projectflow_mcp/server.py`
- `ProjectFlow/projectflow_backend/users/urls.py`,
  `projectflow_backend/urls.py`, `users/views.py`

---

**Resolved By:** Claude Code
**Time to Resolution:** Same session, ~10 minutes once the root cause was found
