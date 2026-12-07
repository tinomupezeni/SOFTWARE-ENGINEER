# ProjectFlow — GitHub Integration Decisions

**Last updated:** 2026-12-07

## GitHub PR notifications — mechanism, scope, and architecture — 2026-12-07
**Chose:** A GitHub App (not OAuth App, not user-pasted PAT) that users
install from a "Connect GitHub" button in ProjectFlow settings. GitHub
pushes webhook events to one account-level endpoint
(`POST /api/integrations/github/webhook/`) in real time. v1 notifies the
connecting user about: PR opened, PR merged/closed, review requested on
their PR, and new PR comments — scoped to events GitHub already considers
"about them" (author/requested-reviewer), not a GitHub-username-to-any-
ProjectFlow-user mapping.

**Alternatives considered:**
- *OAuth App + scheduled polling* (reusing the existing APScheduler
  pattern in `scheduler/jobs.py`): simpler to build, no public webhook
  endpoint or GitHub App registration needed, but not real-time and
  burns GitHub API rate limit per poll per connected user.
- *Personal Access Token + user-managed webhook per repo* (mirrors the
  existing `integrations.AlertWebhook` per-project pattern): least new
  auth infrastructure, but manual per-repo webhook setup is exactly the
  opposite of "as dynamic as possible" — doesn't scale past a couple of
  repos per user and is easy to misconfigure.
- *Notify any ProjectFlow user whose linked GitHub username appears
  anywhere in the payload* (author, any reviewer, any assignee, even if
  they didn't connect that specific flow): more powerful (e.g. a manager
  sees all their team's PR activity) but adds a second resolution path
  (github_user_id → ProjectFlow user, independent of who installed the
  app) and surfaces other people's PR activity to someone who didn't
  explicitly opt into seeing it. Deferred to a possible v2 if asked for.

**Why:** A GitHub App is the only one of the three that is genuinely
"dynamic" per the user's own framing — one registration covers any
number of repos/orgs a user installs it on, webhook event types can be
added later purely by subscribing to more payloads server-side (no
re-auth, no new per-repo setup), and it's real-time rather than
poll-latency-bound. The `AlertWebhook` precedent already in
`integrations/` app validated the signature-verification + throttling
pattern this reuses, but that pattern is per-*project*; GitHub account
linkage is per-*user*, so it's a materially different model shape, not a
copy-paste of `AlertWebhook`.

**Still valid?** Current as of 2026-12-07. Planning only — no code written
yet. See the phased plan below before starting implementation.

## Planned architecture (not yet built)

### Data model (new, exact app placement — `integrations/` vs a new
`github_integration/` app — still a build-time judgment call)
- `GitHubAccountLink`: one per ProjectFlow user who has connected GitHub.
  `user` (OneToOne), `github_user_id` (GitHub's numeric ID — the identity
  anchor; never key off `github_login`, since GitHub logins can be
  renamed), `github_login` (cached display only), `installation_id`,
  `connected_at`, `is_active`.
- `GitHubWebhookDelivery`: append-only idempotency/audit log keyed by
  GitHub's `X-GitHub-Delivery` header (GitHub retries deliveries on any
  non-2xx or timeout; without this, retries would double-notify).
  `event_type`, `action`, `received_at`, and a payload copy — truncated,
  since PR payloads can carry large diff/commit arrays not worth storing
  long-term.

### Webhook endpoint
Single `POST /api/integrations/github/webhook/`, `AllowAny` but verifies
`X-Hub-Signature-256` via `hmac.compare_digest` against a shared app-level
webhook secret (same category of check as `AlertmanagerWebhookView` —
extract a shared signature-verification helper rather than duplicating
it, if the two end up structurally identical). Dedupes via
`X-GitHub-Delivery` before processing. Dispatches via a small
**`(event_type, action) -> handler` registry** — this is the piece that
keeps adding new event types a one-function-one-entry change, not an
endpoint rewrite.

### Identity resolution
Per event type, extract the relevant GitHub actor(s) from the payload
(`pull_request.user` for opened/closed/merged, `requested_reviewer` for
review-requested, `review.user` for a submitted review, `comment.user` for
PR comments), look up `GitHubAccountLink` by `github_user_id`, and notify
exactly the users found — v1 never cross-notifies someone the payload
actor didn't match.

### Notification plumbing
Follows the exact 3-place pattern already documented in
`architecture/system-architecture.md`'s "Notification system" section:
new `Notification.TYPE_*` choices + migration in `users/models.py`, new
`notify_github_*` functions in `users/notification_services.py`, and new
icon/color cases in `NotificationContext.tsx` + `NotificationPanel.tsx`.

**Known gap already identified:** `NotificationPanel.handleViewAction`
calls `navigate(metadata.link)` via react-router — that only works for
*internal* ProjectFlow routes. A GitHub notification's natural link is an
external `github.com/.../pull/N` URL, which `navigate()` cannot open
correctly. This needs a small generic fix (detect an absolute URL in
`metadata.link` and `window.open` it instead of `navigate()`) before
shipping the GitHub notification types, not a GitHub-specific hack.

### Connect flow
"Connect GitHub" button → GitHub App install URL, with a `state` param
(a short-lived signed token identifying which ProjectFlow user is
connecting, since GitHub's own redirect doesn't carry that). The redirect
callback is UX only; the authoritative link is created/confirmed from the
signed `installation` webhook event, not trusted from the redirect alone
(redirects are not signed and can be replayed/forged more easily than a
webhook GitHub itself signs).

### Phased build plan
1. **Backend plumbing** — GitHub App registration (manual, by the
   account owner, outside this codebase — needs App ID, private key,
   webhook secret as settings/env vars), `GitHubAccountLink` +
   `GitHubWebhookDelivery` models + migration, webhook endpoint
   (signature verify + dedupe + registry), connect/callback flow,
   `installation` event handling.
2. **Notifications** — new `Notification` types + migration, `notify_github_*`
   services, handlers for `pull_request` (opened / closed, using the
   `merged` boolean to distinguish merged-vs-closed-unmerged),
   `pull_request` (`review_requested`), `pull_request_review`
   (`submitted`), `issue_comment` (only when `payload.issue.pull_request`
   is present — GitHub routes PR comments through the issue-comment event,
   not a PR-specific one).
3. **Frontend** — `NotificationPanel` icon/color additions, the
   external-link `navigate()` fix above, a "Connect GitHub" section in
   Settings + a new `github_api.ts` client, connection-status display.
4. **Hardening** — tests (bad/missing signature rejected, duplicate
   delivery ID ignored, each event handler notifies the right user and
   no one else), docs for the manual GitHub App registration steps.

## References
- Precedent reviewed: `integrations/models.py` (`AlertWebhook`/`AlertEvent`),
  `integrations/views.py` (`AlertmanagerWebhookView`,
  `AlertmanagerWebhookThrottle`) — per-project webhook + signature +
  throttle pattern, not copied directly since GitHub linkage is per-user.
- `architecture/system-architecture.md` — "Notification system" section,
  the 3-place pattern any new notification type must follow.
