# SAVENS-BLOG-MCP — Memory Index

**Last updated:** 2026-11-29 (post flipped to published)
**Project repo:** /home/shadowe/Projects/savens-blog-mcp
**One-line what-it-is:** An MCP server that publishes Markdown guides (with local images) to Saven's Blog via its existing Django REST API — built so writing a guide + running one tool call replaces hand-pasting into the blog's editor and manually uploading every image.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
A small, standalone Python project (separate repo from `savens-blog`
itself, deliberately — independent lifecycle, not tied to the blog
app's own versioning). Uses the official `mcp` SDK (pinned `<2`, the
stable `FastMCP`-decorator API — `mcp` 2.x renamed that to `MCPServer`
with a different surface; not worth the churn for 4 simple tools).
Talks to `savens-blog`'s existing Django REST API over HTTP — it does
not touch that repo's code or database directly.

## Current state
- **Built and verified end-to-end against production, 2026-11-29.**
  `publish_guide` successfully created a real draft post (id 15,
  `mcp-publish-test-safe-to-delete`) on the live blog
  (`restkblog.restksolutions.co.zw`), with an inline image uploaded and
  confirmed reachable. Getting there surfaced and fixed two real bugs,
  neither in this project:
  1. A critical production infrastructure bug — several backend routes
     (including `/upload/image/`) were stuck in an infinite redirect
     loop due to a gap in the *live* (not repo-committed) Caddy config
     on the shared `restk-vps`. See
     [[SAVENS-BLOG-2026-11-29-upload-and-other-routes-infinite-redirect-loop]]
     in `SAVENS-BLOG`'s own memory for the full root-cause writeup.
  2. This project's own bug: `upload_image` didn't explicitly set the
     multipart part's content type, and the blog's upload endpoint
     validates `image.content_type` exactly — fixed by deriving it via
     `mimetypes.guess_type()` (commit `993b3d3`).
  Unit tests (14, all passing) cover the pure logic — Markdown→HTML
  conversion, local-image-reference resolution/rewriting, and the
  client's login/retry/error-handling paths — all with mocked HTTP.
- **First real post published and now live, 2026-11-29:** "CI/CD to a
  Private VM: Self-Hosted Runner Setup Guide" (post id 16, slug
  `cicd-to-a-private-vm-self-hosted-runner-setup-guide`), including the
  architecture diagram as both an inline image and the featured image.
  Reconstructed from the Claude Docs artifact version of the guide (read
  back via the Docs connector, diagram exported via its screenshot
  capability) rather than the ZCHPC-branded version saved separately to
  the `engineering-guides` library. Flipped from draft to `status: "PB"`
  via `update_guide` and confirmed publicly via an unauthenticated API
  fetch of `blog/posts/<slug>/` (returns `status: "PB"`, with content
  truncated to ~400 chars as expected for an unauthenticated reader —
  not a bug, see the `get_post` note below). The SPA's own
  `/blog/<slug>` page returns `404` for a plain unauthenticated `curl`
  with no special `Accept` header for this post and for the earlier
  draft-test post alike — a site-wide behavior (likely requires a
  browser/JS render or specific headers), not specific to this post, so
  not investigated further here.
- **Five tools:** `publish_guide` (reads a `.md` file, uploads every
  local image it references, rewrites those references to the uploaded
  URLs, converts to HTML, creates the post), `update_guide` (PATCH an
  existing post by slug — only passed fields change; a `markdown_path`
  replaces the body via the same pipeline), `upload_image`,
  `list_categories`, `get_post`.
- **Markdown→HTML now supports GitHub-style task lists**
  (`pymdownx.tasklist`) — plain `markdown` alone rendered `- [ ]` as
  literal bracket text instead of real checkboxes, caught while
  reviewing the first real post before publishing.
- **`get_post` now authenticates.** Found while verifying the first post:
  `savens-blog`'s detail serializer deliberately truncates `content` to
  ~400 chars for unauthenticated requests ("Medium style" preview for
  logged-out readers — confirmed intentional via the backend's own code
  comment, not a bug). `get_post` wasn't sending auth, so it silently
  reported every post as truncated regardless of its real length.
- **Credentials:** `SAVENS_API_URL`/`SAVENS_EMAIL`/`SAVENS_PASSWORD`
  (+ optional `SAVENS_SITE_URL` for a friendly preview link) read from
  the process environment at startup — set wherever the MCP server is
  registered, never committed. The user chose to use an existing
  account (not a dedicated "publishing" account) as the post author.
- **`status` defaults to `"draft"`** — `publish_guide` never makes a
  post publicly visible unless the caller explicitly passes
  `status="published"`.
- **Not yet registered anywhere** — this session built and committed
  the server locally; it hasn't been added to any MCP client's config
  yet (see README.md for an example Claude Code config entry).
- No remote git repo configured yet — `eba1c57` is a local-only initial
  commit.

## Map
- `architecture/`, `decisions/`, `implementation/`, `prompts/`,
  `change-history/` — not yet populated; this is a small, single-session
  project so far. See `savens-blog-mcp/README.md` in the repo itself for
  setup/usage — that's the primary doc, not duplicated here.

## Known gaps / don't trust this for
- The `BlogPostCreateView`/`BlogPostRetrieveUpdateDestroyView` permission
  classes were noted as possibly inconsistent in `savens-blog` itself
  (update view's `permission_classes` reads `AllowAny` despite
  reassigning `author` from `request.user`) — not this project's bug to
  fix, but worth knowing if an unauthenticated update ever behaves
  unexpectedly.
- `markdown_to_html` uses the generic `markdown` library's default
  renderer — it has not been visually compared against what Tiptap's own
  `getHTML()` would produce for the same content. They should be close
  enough (both emit plain semantic HTML) but haven't been diffed.

## Related
- Sibling project: `Project_Memory/SAVENS-BLOG/` (the blog app itself —
  this server is a client of its API, not part of its codebase).
- Bug/issue log entries: see `SOFTWARE-ENGINEER` technical-area folders,
  filename prefix `SAVENS-BLOG-MCP-` (none yet).
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix
  `SAVENS-BLOG-MCP-` (none yet).
