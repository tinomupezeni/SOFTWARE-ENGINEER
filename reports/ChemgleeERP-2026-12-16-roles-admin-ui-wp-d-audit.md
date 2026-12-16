# WP-D: data-driven roles admin UI and capability assignment — audit, no gap found

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Type:** Audit
**Status:** Completed

## Summary
ProjectFlow task 2f4d3cf8 ("Build data-driven roles admin UI and capability assignment", WP-D) asked to let admins
create/edit roles from capability sets and assign users, in both the identity API and UI, with default roles seeded.
Auditing found the entire feature already built, tested, and working: a data-backed `Role` model, a full CRUD
service/API, idempotent default-role seeding synced on every migrate, and a frontend `RolesPage` + `RoleEditorModal`
with a capability catalogue grouped by module and live segregation-of-duties warnings, plus user role assignment on
`UsersPage`. No code changes were made.

## Context / Trigger
Direct continuation of the user's "next item on backlog" instruction, following the WP-C alerts/KPI task earlier this
session.

## Scope
**Included:** verifying every piece the task names (role CRUD, capability-set assignment, user assignment, default
role seeding) against the actual backend and frontend code and test suite.

**Excluded:** no code changes — there was nothing to build or fix. No browser walkthrough was done (not needed to
confirm the audit; the existing test suite already exercises the flows end to end at the API level, and the frontend
code was read directly rather than clicked through).

## Method
Same audit-first approach as the prior three WP-C tasks this session: grep every piece the task names against the
actual code before assuming anything is missing, rather than trusting the backlog description's framing (which,
as with the earlier WhatsApp and alerts tasks, turned out to be describing work substantially completed in earlier,
untracked sessions).

## Decisions & Findings
- **Data-backed roles:** `apps/identity/models.py::Role` (a `ProvenanceModel` with `code`, `name`, `capabilities`
  (JSON list), `seeded_defaults`, `is_system`, `active`) — roles are rows, not the hardcoded `ROLES` dict in
  `apps/identity/domain/roles.py` alone.
- **Create/update/activate/deactivate:** `apps/identity/services/access.py::create_role`, `update_role`,
  `set_role_active`, each audited via `PermissionChange` (`ROLE_CREATED`/`ROLE_UPDATED`/`ROLE_ACTIVATED`/
  `ROLE_DEACTIVATED`).
- **API:** `GET/POST /identity/roles`, `GET /identity/roles/{id}`, `POST /identity/roles/{id}/update`,
  `/activate`, `/deactivate`.
- **Default roles seeded:** migration `0004_seed_default_roles.py` seeds the `Role` table from
  `apps.identity.domain.roles.ROLES` once; `services.access.sync_default_roles()`, wired to Django's `post_migrate`
  signal in `apps/identity/apps.py`, idempotently creates any default role missing and grants capabilities newly
  added to a default afterwards — without ever re-granting a capability an administrator deliberately removed
  (tracked via `seeded_defaults`).
- **Frontend:** `frontend/src/modules/settings/pages/RolesPage.tsx` (list + "New role") and
  `components/RoleEditorModal.tsx` (create/edit a role from the capability catalogue, grouped by module, with live
  segregation-of-duties warnings as capabilities are toggled — not just a static form). User role assignment lives
  on `UsersPage.tsx` via the `users/{id}/set-roles` endpoint.
- **Test coverage:** `apps/identity/tests/` — 25 tests matching `-k role` pass, covering create/update/activate/
  deactivate, capability validation, segregation-of-duties warnings, and the sync-on-migrate behaviour.

## Changes Made
None — this was a verification pass with no gap found.

## Verification
- `pytest apps/identity/ -k role -q`: 25/25 passed.
- Frontend code read directly (`RolesPage.tsx`, `RoleEditorModal.tsx`, `UsersPage.tsx`) confirms the create/edit/
  assign flows are real, not stubs.

## Follow-ups / Deferred
None identified. If the user wants, a future session could still do a live browser walkthrough of the Roles admin
screen for a visual/UX check, but nothing in the code suggests this is needed.

## References
- ADR 0024 (roles as data), `apps/identity/migrations/0003_roles_as_data.py`, `0004_seed_default_roles.py`

---

**Completed By:** Claude (session work for tinomupezeni)
**Duration:** ~25 minutes
