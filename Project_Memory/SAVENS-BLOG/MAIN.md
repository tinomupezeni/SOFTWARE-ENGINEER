# SAVENS-BLOG — Memory Index

**Last updated:** 2026-11-29 (CI/CD pipeline fixes + social-preview fix)
**Project repo:** /home/shadowe/Projects/savens-blog
**One-line what-it-is:** "Saven's Blog" — a full-stack campus blogging platform (Django + React) with several AI-powered add-on microservices (resume builder, recommendations, AI course, analytics, notifications).

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
A pnpm + Turborepo monorepo (`savens-monorepo`) centered on a Django REST
Framework API (`apps/api-core`) and a React/Vite blog frontend
(`apps/web`), plus a separate admin dashboard (`apps/admin`). Posts,
comments, likes, and follows are database-backed (PostgreSQL in
production, SQLite in dev) — not markdown files — authored through a
Tiptap rich-text editor. What makes it non-standard: it bundles several
independent Python microservices alongside the core blog (resume
builder, recommendation engine, AI course generator, analytics,
notifications), and the blog itself integrates OpenAI/Anthropic for
writing assistance, semantic search, and RAG-based Q&A over post
content.

## Current state
- **Architecture:** monorepo (pnpm workspaces + Turborepo). Apps:
  `apps/api-core` (Django 4.2 + DRF, JWT auth via
  `djangorestframework-simplejwt`, PostgreSQL + Redis + Celery),
  `apps/web` (React 18 + TS + Vite + Tailwind + shadcn/ui + TanStack
  Query + Tiptap 2), `apps/admin` (React, uses bun), plus
  `apps/service-resume` (SQLAlchemy + Alembic + WeasyPrint),
  `apps/service-rec`, `apps/service-ai-course`, `apps/service-analytics`,
  `apps/service-notifications` — each a standalone Python service with
  its own `requirements.txt`/Dockerfile. Shared code in
  `packages/{api,types,ui}`.
- **Deployment:** heavily deployment-tooled. Multiple Compose files
  (`infra/docker-compose.{dev,local,prod,vps,deploy,override}.yml`),
  Nginx + Caddy reverse proxy configs, `.github/workflows/{ci,deploy,logs}.yml`,
  a `.shipwright.yml`-based deploy tool, and several root-level shell/
  PowerShell deploy scripts (`deploy-vps.sh`, `full-deploy.sh`,
  `full-deploy.ps1`, `build-and-push.sh`). Images pushed to Docker Hub
  under `tinotenda762/savens-*`. Production runs on the shared
  `restk-vps` (same host as swap-o-sell's old deploy target, TESE,
  Maricho, MLMS, CRM, and ~10 other unrelated client projects, all
  behind one shared Caddy instance). **`infra/Caddyfile` in this repo is
  stale and not what's actually running** — the real, live config is
  hand-maintained directly on the VPS at
  `/home/winstontino/core/Caddyfile` (bind-mounted into the `caddy-proxy`
  container) and routes `restkblog.restksolutions.co.zw` explicitly
  per-path to `savens-backend`/`savens-notifications`/`savens-frontend`
  — don't trust the repo's copy for understanding real routing; always
  diff against the live file first. See
  [[SAVENS-BLOG-2026-11-29-upload-and-other-routes-infinite-redirect-loop]].
- **Recently active work (per last 10 commits, as of 2026-11-29):**
  stabilizing production deployment — a 502 crash-loop caused by a
  missing `sentry-sdk` dependency (documented in `DEPLOY-SENTRY-FIX.md`,
  dated "May 26, 2026" — confirm this date against reality before
  trusting it, it reads like a placeholder/future date), Nginx media
  routing precedence fixes, Shipwright deploy-config iteration, PWA
  mobile/precaching optimization, a new smoke-test suite
  (`smoke_tests/`). Working tree was clean, branch `main`, up to date
  with origin at last check.
- **Resolved 2026-11-29:** `POST /upload/image/` (and several other
  backend routes — search, feed, images, user/follow/messages,
  analytics, recommendations, health) were stuck in an infinite HTTPS
  redirect loop on production, discovered while building
  `savens-blog-mcp` (a sibling project — see
  [[SAVENS-BLOG-MCP]] below). Root cause: the live Caddyfile only
  explicitly routes a subset of backend paths directly to
  `savens-backend`; everything else fell through to an extra hop via
  `savens-frontend`'s nginx, which clobbered `X-Forwarded-Proto` on that
  second hop. Fixed by adding the missing paths to Caddy's explicit
  route list. Full root-cause writeup:
  [[SAVENS-BLOG-2026-11-29-upload-and-other-routes-infinite-redirect-loop]].
  Verified end-to-end: a real draft post with an inline image was
  published via the now-working pipeline (post id 15,
  `mcp-publish-test-safe-to-delete` — safe to delete whenever).
- **CI/CD pipeline was silently broken for `frontend`/`admin` images
  since it was added — fixed 2026-11-29.** `.github/workflows/deploy.yml`
  built these two images via plain `docker build-push-action` against
  their own app directories, but both Dockerfiles expect a pre-built
  `dist/` that neither the Dockerfile nor the workflow ever created —
  every run failed for these two services specifically (going back to
  at least 2026-05), with frontend/admin deploys actually happening
  manually/out-of-band instead (`QUICK-DEPLOY.md`, `full-deploy.sh`).
  Fixed by making both Dockerfiles multi-stage (pnpm/turbo build stage +
  nginx stage, monorepo root as context) and pointing the workflow's
  matrix at `context: .` with an explicit `dockerfile:` for those two
  entries. Two more bugs surfaced immediately once this started actually
  working: a stale host bind-mount for `admin`'s `nginx.conf` in
  `infra/docker-compose.deploy.yml` (removed — baked into the image now),
  and `appleboy/ssh-action`'s default 10-minute `command_timeout` being
  too short once every deploy had to re-pull all 8 images (raised to
  `30m`). See
  [[SAVENS-BLOG-2026-11-29-frontend-admin-ci-build-silently-broken]],
  [[SAVENS-BLOG-2026-11-29-admin-container-stale-nginx-conf-bind-mount]],
  [[SAVENS-BLOG-2026-11-29-deploy-ssh-command-timeout-too-short]].
- **Shared article links showed the generic site logo instead of the
  post, on WhatsApp etc. — fixed 2026-11-29.** The SPA is 100%
  client-rendered, so link-unfurling crawlers never saw per-article
  data. Added `ArticleSocialPreviewView`
  (`/social-preview/article/<slug>/`) that server-renders per-post
  `og:*`/`twitter:*` tags, with nginx routing known crawler User-Agents
  on `/article/:slug` to it (everyone else still gets the normal SPA).
  Hit the *same* X-Forwarded-Proto redirect-loop bug again in a new
  spot while wiring this up — see
  [[SAVENS-BLOG-2026-11-29-article-links-show-site-logo-not-post-preview]]
  for the full writeup and why the original Caddy-allowlist fix alone
  didn't cover this route (it's only reachable via an *internal* nginx
  rewrite, never a fresh request back out through Caddy).
- **Repo ownership moved mid-session:** `git push` to
  `https://github.com/Rest-creator/savens-blog.git` now returns a
  "This repository moved" notice pointing to
  `https://github.com/restk-solutions/savens-blog.git` — pushes still
  succeed via redirect, but update the remote URL next time this is
  touched to avoid relying on GitHub's redirect indefinitely.
- **Known broken, not yet fixed — found 2026-11-29, not yet addressed:**
  `.env.prod` and `.env.vps` are **tracked in git** (not gitignored),
  containing key names for `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`,
  `DJANGO_SECRET_KEY`, `JWT_SECRET_KEY`, `POSTGRES_PASSWORD`,
  `DB_PASSWORD`, `SECRET_KEY_BASE`. Did not inspect the actual values
  (blocked by this session's own safety guardrail, and not something to
  casually read regardless) — but even if currently placeholder values,
  committing files with these exact key names to git history is a
  standing risk the moment real values are ever filled in, and if the
  values already ARE real, every past and future viewer of this repo's
  history has them. Confirmed via `git log --follow`: `.env.vps` has
  been tracked since the very first commit ("Initial commit: Savens
  Blog v1"), `.env.prod` since an early commit ("Updated diss") — both
  are baked into the full git history, not just added recently.
  `.gitignore` already has `.env`/`.env.local` patterns but — a literal
  gap, not a deliberate exclusion — neither matches `.env.prod` or
  `.env.vps`. This needs a decision from the project owner: audit
  whether real secrets were ever committed (inspect the historical file
  contents directly, not just the current working tree, in case values
  changed over time), rotate anything that was ever real, and add both
  filenames (or a `.env.*` pattern) to `.gitignore` going forward. A
  rewrite of git history would also be needed to fully scrub any real
  secret that was committed, since removing the file now doesn't erase
  it from past commits.
- **In progress / unclear:** `MONOREPO_IMPLEMENTATION_PLAN.md` and
  `GAP_ANALYSIS.md` suggest the monorepo restructuring may itself be
  partially complete. `SUPABASE_TRANSITION_PLAN.md` suggests a possible
  migration away from self-hosted Postgres — status (planned/abandoned)
  not yet verified. `PLAN.md` is a 13-week roadmap (recommendation
  engine → PWA/offline → search/perf → Celery tasks → nginx/infra); no
  single source of truth yet for what's actually done vs. still pending
  across the `apps/service-*` directories.

## Map
- `architecture/` — not yet populated (orientation-only session so far,
  see Known gaps).
- `decisions/` — not yet populated.
- `implementation/` — not yet populated.
- `prompts/significant-tasks.md` — not yet created.
- `change-history/` — not yet created.

## Known gaps / don't trust this for
- This memory set was created 2026-11-29 from a single orientation pass
  (an Explore-agent survey, not a deep read of any one app's code) —
  verify anything load-bearing against the actual code before acting on
  it, especially for any one of the 5 microservices (none individually
  inspected yet).
- **Root-level documentation is stale relative to the actual repo
  structure:** `README.md` and `CLAUDE.md` both describe an older/
  simpler layout (`blog-backend/`, `blog-frontend-main/`, `admin-main/`,
  `ResumeMaker/`) that doesn't match the current `apps/*` monorepo
  layout. Don't trust either file's directory references without
  cross-checking against the real `apps/` tree.
- Root also has several loose, likely-ad-hoc Python scripts
  (`check_db.py`, `seed_db.py`, `test_client.py`, `test_rec_flow.py`,
  `test_resume_system.py`, `migrate_imports.py`) outside any app
  directory — not yet determined whether these are still used or dead.
- The `.env.prod`/`.env.vps` git-tracking issue above is unresolved —
  treat it as live risk, not a historical note, until addressed.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `SAVENS-BLOG-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix
  `SAVENS-BLOG-` (none yet).
- Sibling project: `Project_Memory/SAVENS-BLOG-MCP/` — a standalone MCP
  server (separate repo) that publishes Markdown guides to this blog via
  its existing REST API (`/login/`, `/upload/image/`, `/blog/posts/`).
  Built 2026-11-29, not yet exercised against this app's real API.
