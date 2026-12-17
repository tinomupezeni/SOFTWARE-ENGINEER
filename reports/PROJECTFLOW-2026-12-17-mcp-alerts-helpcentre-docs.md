# Document projectflow-mcp-alerts in ProjectFlow's help centre

**Date:** 2026-12-17
**Project:** ProjectFlow (backend repo, `staging`)
**Type:** Documentation
**Status:** Completed

## Summary

The user asked for ProjectFlow's own documentation to reflect the new
`projectflow-mcp` work done earlier the same session (task-project display,
a notifications-endpoint bug fix, and — the big addition — the
`projectflow-mcp-alerts` desktop-notification watcher). Updated the
backend's bundled help-centre content (`helpcenter/content/*.md`) rather
than writing new documentation elsewhere, since that's where this product
already documents the MCP integration.

## Context / Trigger

Direct user request, immediately following the `projectflow-mcp` v0.2.3
work (task-project display, notifications-endpoint fix, generic
notification polling in the alerts watcher, published to PyPI). The user
asked to first pull the latest `staging` code in both ProjectFlow repos
before making the documentation change.

## Scope

**Included:** updating the three existing help-centre articles that already
reference the MCP integration (`connect-mcp-server.md`,
`choose-how-youre-notified.md`, `feature-overview.md`) to cover
`projectflow-mcp-alerts`, which had **no documentation at all** before this
— the install/configure sections only ever covered the MCP server tools
themselves, not the separate alert watcher.

**Explicitly excluded:**
- The new frontend `HelpApiDocs.tsx` page (a ReDoc-embedded OpenAPI
  reference, pulled in from `staging` this session) — it documents the raw
  REST API for external integrators, unrelated to the MCP client package,
  and has no MCP mentions to update.
- Did not attempt to run `seed_help_centre` against any live or local
  database this session (see Decisions & Findings) — this was a source/docs
  change, left to the normal deploy pipeline to actually seed.
- No changes to `projectflow-mcp` itself in this piece of work — that was
  already done and published earlier the same session (see
  `reports/PROJECTFLOW-MCP-2026-12-17-task-project-and-notification-alerts.md`).

## Method

1. Per the user's explicit instruction, pulled `origin/staging` in both
   `projectflow_backend` and `projectflow-hq` first (stashing two
   incidental local-only changes in the backend — a dev `db.sqlite3` binary
   diff and a no-op `deploy_upload.sh` diff — rather than discarding them,
   since `git status` showed them as pre-existing local state, not
   something to blow away without checking).
2. Grepped the backend for every existing MCP reference
   (`projectflow-mcp|MCP server|mcp-alerts|Model Context Protocol`) to find
   every place documentation needed updating, rather than guessing a single
   location.
3. Read `connect-mcp-server.md` in full (the primary MCP doc) and the two
   cross-referencing articles (`feature-overview.md`, `track-features.md`)
   before editing, to match existing tone/structure rather than writing a
   disconnected new section.
4. Read `alerts.py`'s actual `cmd_install` implementation in the
   `projectflow-mcp` repo to describe the real install flow accurately
   (what it prompts for, where it writes config, the exact CLI subcommands)
   rather than writing plausible-sounding but wrong instructions.
5. Read `helpcenter/management/commands/seed_help_centre.py`'s docstring to
   understand its versioning mechanism (`CONTENT_VERSION`, re-seed-once
   semantics, never overwriting an Admin-edited article) before editing, and
   bumped the version constant so the edit isn't silently skipped on next
   deploy.
6. Validated the edited Markdown files' front matter would still parse
   correctly under the command's actual `parse_article` parsing logic
   (manually re-implementing its simple `"---"`-split logic against the
   three edited files), since the local Python venv was missing a
   dependency (`drf_spectacular`, added in the very `staging` pull) and
   running the real management command end-to-end wasn't possible without
   first fixing an unrelated environment problem out of scope for a docs
   change.

## Decisions & Findings

- **Updated existing articles rather than creating a new one.** The MCP
  integration already had a dedicated, well-structured how-to
  (`connect-mcp-server.md`) with install/configure/capabilities/permissions
  sections — the alert watcher is a feature of the same PyPI package, so it
  became a new numbered step (`## 3. Get desktop notifications (optional)`)
  in that same article, plus one cross-reference from
  `choose-how-youre-notified.md` (the natural place a user looking for
  "how do I get pinged" would already be) and a one-sentence mention in
  `feature-overview.md`'s existing MCP bullet.
- **Described the actual, current behavior, not an idealized one.** The doc
  explicitly lists what the watcher covers now: new tasks, new messages,
  and — because `check_notifications` polls the backend's generic
  `Notification` feed — every category that model represents (task due
  dates, status changes, mentions, checklist/sprint/meeting reminders,
  witness requests), plus opt-in GitHub PRs. This list was derived from
  actually reading `alerts.py` and `users/notification_services.py` earlier
  the same session, not written from assumption.
- **Did not try to seed/apply this against a live database this session.**
  `seed_help_centre` runs automatically on backend container start per its
  own docstring ("Runs automatically when the backend container starts");
  bumping `CONTENT_VERSION` is the correct and sufficient mechanism to make
  that happen on the next real deploy. Forcing a local run would have
  required first fixing the local venv's missing `drf_spectacular`
  dependency (visible after the `staging` pull added it to
  `requirements.txt`), which is a separate, pre-existing environment issue
  not touched in this session.

## Changes Made

`projectflow_backend` repo, `staging` branch, commit `9bb0fc2` (pushed to
`origin/staging`):
- `helpcenter/content/connect-mcp-server.md`: new `## 3. Get desktop
  notifications (optional)` section (install/run/status/uninstall
  commands, what it covers, Linux/systemd requirement), intro paragraph and
  summary/tags front matter updated, permissions section mentions the
  separate `~/.config/projectflow-alerts/config.env`.
- `helpcenter/content/choose-how-youre-notified.md`: new "Desktop
  notifications, without a browser tab open" section cross-linking to the
  MCP article.
- `helpcenter/content/feature-overview.md`: one sentence added to the
  existing MCP bullet.
- `helpcenter/management/commands/seed_help_centre.py`: `CONTENT_VERSION`
  bumped `help-2026-12-mcp-server` → `help-2026-12-17-mcp-alerts`.

## Verification

- Manually re-ran the management command's exact front-matter-parsing logic
  (`text.split("---", 2)` + line-by-line `key: value` parse) against all
  three edited files in a standalone Python snippet — all three parsed
  cleanly with the expected `slug`/`order` values. Could not run the real
  `python manage.py seed_help_centre --force` end-to-end due to the
  unrelated stale-venv issue noted above.
- Cross-checked the new install/usage text against `alerts.py`'s actual
  `cmd_install` function (env var precedence, config file path and
  permissions, systemd unit names) rather than describing it from memory.

## Follow-ups / Deferred

- The local `projectflow_backend` venv is missing `drf_spectacular` (and
  possibly other newly-added dependencies) after this session's `staging`
  pull added it to `requirements.txt` — a `pip install -r requirements.txt`
  (or venv rebuild) is needed before anyone can run management commands or
  the dev server locally again. Not fixed here; out of scope for a docs
  change and not something to silently reach for mid-task.
- Whether/when to actually deploy `staging` (which would trigger the real
  `seed_help_centre` run against production) wasn't asked for and wasn't
  done.

## References

- `reports/PROJECTFLOW-MCP-2026-12-17-task-project-and-notification-alerts.md`
  (the `projectflow-mcp` work this documentation describes)
- `Backend_and_API/PROJECTFLOW-MCP-2026-12-17-wrong-notifications-endpoint-path.md`
- `Project_Memory/ProjectFlow/MAIN.md` (updated alongside this report)
- `projectflow_backend` commit `9bb0fc2`

---

**Completed By:** Claude Code (direct execution)
**Duration:** ~20 minutes
