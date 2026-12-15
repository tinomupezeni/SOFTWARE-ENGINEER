# ChemgleeERP: WhatsApp bot (manufacturing formulas, staff, quick overviews)

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Gap closure (admin-linking capability) + demo verification
**Status:** Completed

## Context / Trigger
First post-WP-A ProjectFlow task: "Build interactive WhatsApp bot for manufacturing formulas, staff, and quick
operational lookups" — already `IN_PROGRESS` in ProjectFlow, worked next per the user's "work through the backlog
sequentially with TDD" instruction.

## Scope
Verify the WhatsApp bot (docs/api/whatsapp-bot-contract.md, ADR 0022 WP-C) is actually usable end to end — not
just unit-tested in isolation — and close any real gap found, following the TDD/verify/log workflow used
throughout WP-A.

## Method
1. Read the full contract (`docs/api/whatsapp-bot-contract.md`): a strictly separated Node.js transport
   (`whatsapp-bot/`) and a Django "all the intelligence" side (`bff/views/whatsapp.py`,
   `bff/composers/whatsapp.py`), HMAC-SHA256 signed in both directions.
2. Found the Django side fully built: a complete menu composer (home, manufacturing formulas/MOs, staff
   directory/activity, overview KPIs/stock/alerts) with its own passing contract tests
   (`bff/tests/test_whatsapp_bot.py`), plus a working Node.js interface (`whatsapp-bot/`) with its own test suite.
3. Checked whether any real account could ever be linked to it: grepped every identity API view/serializer/service
   for `whatsapp_number`. Found only a read-only resolver (`find_active_user_by_whatsapp`) — **no create or
   update path existed anywhere**, despite the contract's own denial-message text promising an admin could add one.
4. Wrote failing tests first (`apps/identity/tests/test_access.py`): a service-level test
   (`test_whatsapp_number_can_be_linked_and_unlinked`) and an API-level test
   (`test_api_links_and_unlinks_a_whatsapp_number`), confirmed both red (`AttributeError`, then `404`).
5. Implemented `identity.services.access.set_whatsapp_number` (capability `identity.manage`, E.164 validation,
   uniqueness check, audit trail via a new `PermissionChange.USER_WHATSAPP_CHANGED` action), `POST
   /identity/users/{id}/whatsapp`, exposed via `identity.public.set_whatsapp_number`, added the field to
   `UserAdminSerializer`, documented the route in `docs/api/api-contract.md`. Tests went green.
6. Linked two demo users (`farai`/production supervisor, `chipo`/GM) via the new public function in
   `demo/master.py`, then wrote a demo-seed test (`_whatsapp_bot_is_linked_and_exercised`) that drives the real
   signed `POST /bff/v1/whatsapp/interact` contract — not bff internals (import-linter correctly rejected a first
   attempt that imported `bff.composers.whatsapp` directly from `demo/`) — through home, the formulas list and an
   ingredient-detail drill-down, the staff directory, and the overview KPIs screen, all against real demo data.

## Decisions & Findings
- The bot itself (menus, routing, formatting, capability enforcement) needed no changes — it was correctly built.
- The genuine gap was entirely on the admin side: nobody could ever link a number to an account, so the fully-built
  bot was unusable by design, not by bug. Logged as its own bug entry (see References) since this is exactly the
  "silent misconfiguration / missing capability" class the global dev-log rule covers, even though nothing was
  ever "broken" in the sense of a regression.
- Kept the demo's linking step going through the public admin API (`identity.public.set_whatsapp_number`), not a
  direct ORM write, specifically so the demo's own regression suite keeps this capability load-bearing.

## Changes Made
- `backend/apps/identity/models.py`: new `PermissionChange.USER_WHATSAPP_CHANGED` audit action
  (+ migration `0005_alter_permissionchange_action.py`).
- `backend/apps/identity/services/access.py`: `set_whatsapp_number`.
- `backend/apps/identity/api/{views,serializers,urls}.py`: `UserSetWhatsAppView`, `SetWhatsAppInput`,
  `POST /identity/users/{id}/whatsapp`, `whatsapp_number` added to `UserAdminSerializer`.
- `backend/apps/identity/public.py`: `set_whatsapp_number` exported for other modules/the demo.
- `backend/apps/identity/tests/test_access.py`: the two new tests above.
- `docs/api/api-contract.md`: documented the new route.
- `backend/demo/catalogue.py`: `WHATSAPP_NUMBERS` (farai, chipo).
- `backend/demo/master.py`: links them during `create_users`.
- `backend/demo/tests/test_seed_demo.py`: `_whatsapp_bot_is_linked_and_exercised`.
- Commits `52d7c80` (identity feature) and `63c284c` (demo wiring) on `experimental`, pushed as `a675bb4` after
  two rebases onto concurrent upstream work (ADR 0115 payroll/commissions fixes, then ADR 0109 sales-pipeline
  currency fixes — neither touched identity/demo/bff, zero conflicts).

## Verification
- `cd backend && lint-imports` — 29/29 kept (caught and fixed a real module-boundary violation: the demo test's
  first draft imported `bff.composers.whatsapp` directly, which `demo is not allowed to import bff` correctly
  rejected — rewritten to go through the real signed HTTP contract instead).
- `cd backend && ruff check .` — clean.
- `cd backend && pytest -q` — full suite green, including `verification/`, both before and after each rebase.
  One conformance test failure was caught and fixed along the way: `verification/test_api_conformance.py` flagged
  the new route as undocumented until `docs/api/api-contract.md` was updated.
- `cd frontend && npm run typecheck && npm run lint` — clean (no frontend files touched).

## Follow-ups / Deferred
- No Settings/Staff-directory UI control yet exists to call `POST /identity/users/{id}/whatsapp` — it's reachable
  only via direct API call today. A small form field belongs on the staff/user admin screen; left as a follow-up
  since this task's scope was the bot itself, not the identity admin UI, and the capability is now at least usable
  by direct API call or a future UI pass.
- The bot's own `input.text` free-text path (the contract mentions "a formula search term when prompted") is
  accepted by `compose_whatsapp_response`'s signature but never actually routed on — every text message falls
  back to Home regardless of content. Not required by this task's three named areas (formulas, staff, overviews,
  all of which are button/list-driven), but worth a future look if search-by-text is wanted.

## References
- `docs/api/whatsapp-bot-contract.md`, `docs/api/whatsapp-bot-openapi.yaml`.
- Bug log: `Backend_and_API/ChemgleeERP-2026-12-15-whatsapp-bot-had-no-way-to-link-a-number.md`.
- ADR 0022 WP-C.

---

**Completed By:** Claude (session with user)
**Duration:** One session; two rebases onto concurrent upstream work
