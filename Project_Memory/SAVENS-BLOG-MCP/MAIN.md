# SAVENS-BLOG-MCP — Memory Index

**Last updated:** 2026-11-29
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
- **Built 2026-11-29, not yet exercised against a live blog instance.**
  Unit tests (10, all passing) cover the pure logic — Markdown→HTML
  conversion, local-image-reference resolution/rewriting, and the
  client's login/retry/error-handling paths — all with mocked HTTP. The
  actual `/login/`, `/upload/image/`, and `/blog/posts/` endpoints have
  never been hit for real from this project; that's the first thing to
  do before trusting it for anything that matters.
- **Four tools:** `publish_guide` (the main one — reads a `.md` file,
  uploads every local image it references, rewrites those references to
  the uploaded URLs, converts to HTML, creates the post),
  `upload_image`, `list_categories`, `get_post`.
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
- Never tested against a real, running `savens-blog` instance (local or
  deployed) — the HTTP interaction is only as correct as the Explore
  agent's reading of `savens-blog`'s views/serializers was. Verify
  against the real API before relying on it for an actual publish.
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
