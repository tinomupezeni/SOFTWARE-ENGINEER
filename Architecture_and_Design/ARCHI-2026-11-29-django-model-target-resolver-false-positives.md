# Django FK/M2M target resolver produced widespread false-positive "unresolved target" diagnostics

**Date:** 2026-11-29
**Project:** ARCHI
**Environment:** Development (VS Code extension, used against the SWAP-O-SELL Django backend)
**Severity:** Medium
**Status:** Resolved

## Summary
Archi's Python model scanner (`src/pythonModels.ts`, feeding its
architecture/data-map diagrams) flags any Django `ForeignKey`/
`ManyToManyField` whose target it can't resolve as an "unresolved target"
diagnostic. Running it against the SWAP-O-SELL backend produced ~30 such
diagnostics — but every single one was a resolver limitation, not a real
problem in that codebase (`python manage.py check` there reports zero
issues). Three independent gaps in the resolver all happened to be hit by
that project's layout.

## Symptoms
- Diagnostics like `Product.user: unresolved target settings.AUTH_USER_MODEL in backend`,
  `Comment.content_type: unresolved target ContentType in backend`, and
  `SwapOffer.conversation: unresolved target modules_messaging.Conversation in backend`
  across every model using `settings.AUTH_USER_MODEL`, a Django contrib
  model, or a cross-app string reference.

## Environment Details
- **Server/Host:** local dev, VS Code extension
- **Services Affected:** Archi's data-map/architecture diagram accuracy for
  any Django project with a non-default settings layout, use of contrib
  models, or an `AppConfig.label` that differs from its folder name
- **Related Components:** `src/pythonModels.ts` (`analyzePythonModels`,
  `appFromPath`), `src/modelWorkspace.ts` (`authUserSetting`,
  `analyzeModelWorkspaces`)

## Investigation Steps

### 1. Initial Diagnosis
Cross-checked Archi's diagnostics against SWAP-O-SELL's own
`python manage.py check` (zero issues) and direct inspection of its
models — confirming every flagged FK was correctly written Django code,
pointing the investigation at Archi's resolver rather than the target
project.

### 2. Root Cause Analysis
Traced each diagnostic category to its source in `pythonModels.ts`:
`fieldTarget()` (extracts the raw `to=`/positional target expression),
the resolution loop at the bottom of `analyzePythonModels` (where
`settings.AUTH_USER_MODEL` is substituted via an injected map and a bare
or dotted name is looked up in `byModel`), and `appFromPath()` (derives a
Django app label from folder structure alone).

### 3. Key Findings
- **`settings.AUTH_USER_MODEL`:** `authUserSetting()` in
  `modelWorkspace.ts` only probed three hardcoded filenames
  (`config/settings/base.py`, `config/settings.py`, `settings.py`)
  relative to a service's root. SWAP-O-SELL's settings module is at
  `backend/swaposell/settings.py` — a very common
  `django-admin startproject`-style nested layout — which matches none of
  the three, so the lookup always failed silently.
- **Django contrib models:** `ContentType`, `auth.Group`, `auth.Permission`
  etc. are never discovered at all — Archi only indexes models from
  `models.py` files inside the scanned workspace, and contrib models live
  inside the installed Django package. There was no concept of a "known
  external/builtin model" anywhere in the codebase.
- **App label from folder path:** `appFromPath()` assumes a Django app's
  label equals a path segment (the folder after a literal `apps/`, or the
  folder containing `models.py`). SWAP-O-SELL's `modules/messaging`
  package declares `label = "modules_messaging"` in its `apps.py` — a
  mismatch the path heuristic can't detect — so every cross-app
  `"modules_messaging.Conversation"`-style reference failed to match.

## Root Cause
The resolver models Django's dynamic, registry-based model resolution
(string app-label lookups, settings indirection, contrib apps bundled
with the framework) using static, path-based heuristics with no real
Django-awareness — three different corners of that gap were all exercised
by one real-world project's layout.

## Prevention / Rule
**Guardrail:** the three new unit tests added in
`test/pythonModels.test.ts` (AUTH_USER_MODEL resolution, builtin contrib
model resolution, `appLabels`-driven cross-app resolution) pin this
behavior going forward — any future change to the resolution loop that
regresses one of these three cases now fails CI (`npm test`) immediately
instead of silently reappearing as diagnostic noise.

## Solution

### Immediate Fix
- `modelWorkspace.ts`: replaced the three-fixed-path settings search with
  a glob (`**/settings.py`, `**/settings/*.py`, `**/settings/**/*.py`)
  scoped to each service's paths.
- `pythonModels.ts`: added `DJANGO_BUILTIN_APPS` /
  `DJANGO_BUILTIN_BARE_MODELS` and `builtinDjangoTarget()`, with a lazy
  per-owner synthetic node (`builtinTargetDraft()`) created the first time
  a relation resolves to one, so repeated references share a node instead
  of duplicating it; edges to it use the normal `declared` confidence.
- `modelWorkspace.ts` + `pythonModels.ts`: added `apps.py` scanning
  (`appConfigLabel()`) building a directory→label map
  (`ModelOptions.appLabels`), consulted by a new `appLabelFor()` ahead of
  the old `appFromPath()` folder-guess fallback.

### Long-term Fix
Covered by the new tests; no further action planned unless another
Django layout surfaces a fourth resolver gap.

## Prevention
- [x] Code changes required (all three fixes implemented)
- [x] Regression tests added (3 new tests, `test/pythonModels.test.ts`)

## Related Issues
- Surfaced while investigating false-positive diagnostics reported
  against `SWAP-O-SELL` — see that project's
  `Project_Memory/SWAP-O-SELL/MAIN.md` for the context that triggered
  this investigation.

## References
- `src/pythonModels.ts`
- `src/modelWorkspace.ts`
- `test/pythonModels.test.ts`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~45 minutes
