# Django specifics in the model resolver (`src/pythonModels.ts` + `src/modelWorkspace.ts`)

Archi's Django model scanner has no real Python/Django runtime — it's a
pure syntax-tree scan (`@lezer/python`) over `models.py` files, so
anything Django resolves dynamically at import time has to be re-derived
with static heuristics. As of 2026-11-29 there are three such mechanisms,
each with a known limitation to watch for:

## 1. `settings.AUTH_USER_MODEL` → concrete model
- `modelWorkspace.ts::authUserSetting()` parses a settings file for a
  top-level `AUTH_USER_MODEL = "app.Model"` assignment.
- `analyzeModelWorkspaces()` globs `**/settings.py`, `**/settings/*.py`,
  and `**/settings/**/*.py` under each service's declared `paths`, taking
  the first match that defines it. (Before 2026-11-29 this checked only
  three hardcoded filenames — `config/settings/base.py`,
  `config/settings.py`, `settings.py` — and silently failed for any other
  layout, e.g. `<project_package>/settings.py`.)
- The resolved value is passed into `analyzePythonModels` as
  `options.authUserModels: Record<serviceLabel, "app.Model">` and
  substituted wherever a relation's raw target string is literally
  `'settings.AUTH_USER_MODEL'` (`pythonModels.ts`, in the Django branch of
  the edge-resolution loop).
- **Known limitation:** only matches a plain string-literal assignment.
  `AUTH_USER_MODEL` set via a variable, `os.environ.get(...)`, or a
  conditional won't be caught — this is an accepted scope limit, not a bug
  to chase without a concrete project hitting it.

## 2. Django contrib / builtin models as FK targets
- `ContentType`, `auth.Group`, `auth.Permission`, etc. live inside the
  installed Django package, never in a scanned project folder — the
  resolver has no way to find a "real" node for them by scanning source.
- `DJANGO_BUILTIN_APPS` (a set of contrib app labels) and
  `DJANGO_BUILTIN_BARE_MODELS` (a map for bare class-reference targets
  like `to=ContentType`) in `pythonModels.ts` classify a target as
  "builtin" if either: it's dotted and the app prefix is a known contrib
  app, or it's a bare name in the known-bare-models map.
- `builtinTargetDraft(owner, canonical)` lazily creates one synthetic
  `ModelDraft`/`GraphNode` per `(owner, canonical-name)` pair the first
  time it's referenced, cached in `builtinDrafts`, so multiple FKs to the
  same builtin model (e.g. several models' `content_type` fields) share
  one node instead of duplicating it. These nodes have `evidence: []`
  (there's no real source location to point at) but the *edges* to them
  still carry real evidence (the FK field's own source location) and
  `confidence: 'declared'`.
- **Known limitation:** the bare-name table is a short, manually
  maintained list (`ContentType`, `Group`, `Permission`, `Session`,
  `Site`). A project importing some other contrib model by bare name
  (rare) would still report unresolved — extend
  `DJANGO_BUILTIN_BARE_MODELS` if that comes up.

## 3. Django app label vs. folder name
- `appFromPath()` (unchanged, still the fallback) guesses an app's label
  from its folder path — the folder after a literal `apps/` segment, or
  the folder containing `models.py`/`models/`. This works for the common
  case but breaks when a project's `AppConfig.label` doesn't match its
  folder name (e.g. folder `messaging` declaring
  `label = "modules_messaging"` in `apps.py` — this is exactly the layout
  that first surfaced this gap, in the external SWAP-O-SELL project).
- `modelWorkspace.ts::appConfigLabel()` now also globs `**/apps.py`
  across each workspace folder, parses each for a class body's `label =`
  (preferred) or `name =` (app label defaults to its last dotted segment)
  assignment, and builds a `Record<directory, label>` map
  (`ModelOptions.appLabels`).
- `pythonModels.ts::appLabelFor()` tries the model file's own directory,
  then its parent directory, against that map before falling back to
  `appFromPath()`.
- **Known limitation:** `appConfigLabel()` doesn't verify the class
  actually extends `AppConfig` — it just reads `label`/`name` off any
  top-level class body in an `apps.py` file. This mirrors the existing
  simplifying assumption in `authUserSetting()` (which doesn't verify
  Django-ness either) and is an accepted scope limit for a syntax-only
  scanner with no real import resolution.

## Tests
`test/pythonModels.test.ts` — three cases added 2026-11-29, one per
mechanism above (the app-label test is written as a pair: resolution
fails without `appLabels`, succeeds with it, to pin the actual behavior
change rather than just the happy path).

## Related
- Bug log:
  `Architecture_and_Design/ARCHI-2026-11-29-django-model-target-resolver-false-positives.md`
