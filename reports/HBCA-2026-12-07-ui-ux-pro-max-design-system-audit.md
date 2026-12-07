# UI/UX Pro Max & Design System Audit of hbcaClassroom

**Date:** 2026-12-07
**Project:** HBCA (hbcaClassroom)
**Type:** Audit (UI/UX & Design System)
**Status:** Completed

## Summary
Audited the `hbcaClassroom` React 19 + Tailwind v4 frontend (`frontend/src/`, 50+ pages and 60+ components) using the `ui-ux-pro-max`, `design-system`, and `ui-styling` skills while respecting HBCA's intentional 2G / low-end Android / daylight constraints (`CLAUDE.md`). Found strong baseline discipline (0 forbidden `text-gold`, 0 shadows/blurs, 0 `<16px` inputs, 0 non-semantic clickable `<div>`s, 0 hardcoded Tailwind palette colors, 0 `<img>` missing `alt`, all 10 tables wrapped in `overflow-x-auto`), alongside 9 concrete UX/UI and design-system gaps led by severe mobile navigation overload (14–16 flat top tabs), duplicate form field IDs, missing touch press feedback in Scholar mode, structural emoji icons, and sub-44px `<button>` touch targets.

## Context / Trigger
User installed `nextlevelbuilder/ui-ux-pro-max-skill` globally for `agy` and requested a UI/UX & design-system gap audit of the LMS.

## Scope
- **Included:** `frontend/index.html`, `frontend/src/index.css`, `frontend/src/theme/explorer.css`, `frontend/src/components/AppShell.tsx`, `frontend/src/components/ui.tsx`, and static scans across all `.tsx` and `.css` files in `frontend/src/`.
- **Excluded (intentional domain trade-offs, NOT flagged as gaps):** No webfonts, no shadows/blurs/decorative gradients, system sans/mono pairing, and tight bundle budgets (`CLAUDE.md`).

## Method
1. Queried `ui-ux-pro-max/scripts/search.py` for LMS product profile and mobile/web accessibility UX guidelines.
2. Ran `design-system/scripts/validate-tokens.cjs` across `frontend/src/`.
3. Ran targeted Python AST/regex audits across all `.tsx`/`.css` files for raw hex colors, `text-gold`, shadows/blurs, `<16px` inputs, `<44px` buttons, non-semantic click handlers, hardcoded Tailwind colors, structural emojis, `prefers-reduced-motion`, `alt` attributes, `hover:` vs `active:` touch feedback, table wrappers, `safe-area-inset`, and dark-mode controls.

## Decisions & Findings

### Strengths (Already Meeting or Exceeding Standards)
- 0 `text-gold` AA contrast violations, 0 shadows/blurs/gradients in `.tsx`, 0 `<16px` form inputs, 0 clickable `<div>`/`<span>`/`<li>`, 0 raw Tailwind palette classes (`bg-red-*`, `text-gray-*`), 0 `<img>` without `alt`, 10/10 `<table>` files wrapped in `overflow-x-auto`, `prefers-reduced-motion` honored in `index.css` and `explorer.css`, skip-to-content link, per-route `document.title` with unread count, and content-shaped skeletons.

### Prioritized Gaps Found
1. **[HIGH — Navigation Overload] 14–16 flat top-level tabs in `AppShell.tsx:12-35`:** Students/teachers get 14 horizontal tabs (`Today` through `Reports`) and admins get 16 in a single scrollbar-hidden `.tabs` strip. On a 360px phone, ~10 destinations are hidden off-screen with no grouping, bottom nav, or overflow affordance.
2. **[HIGH — Accessibility] Duplicate HTML IDs & incomplete `Textarea` in `ui.tsx:212, 243-262`:** `Field` and `Textarea` derive `id` from the label string (`f-${label}` / `t-${label}`) instead of React `useId()`, causing duplicate IDs when two forms/rows share a label; `Textarea` also lacks `id`, `hint`, `error`, `aria-invalid`, and `aria-describedby`.
3. **[HIGH — Touch Targets] Sub-44px raw `<button>` controls:** Multiple raw `<button>` elements (e.g. `DiscussionsPanel.tsx:300,593`, `AskPanel.tsx:169,194`, `LinkPicker.tsx:99,122`, `NotebookShelf.tsx:129,149`, `StoryCover.tsx:78,93`, `RichText.tsx:221`) omit `min-h-11` / 44px sizing.
4. **[MEDIUM — Touch Feedback] `hover:` without `active:` in Scholar mode (`ui.tsx:175-180`):** 125 `hover:` utilities vs only 9 `active:` across `.tsx`. `explorer.css` adds `:active` scale feedback for Explorer, but Scholar (teachers, older students, parents, admins) has zero pressed-state feedback on touch devices.
5. **[MEDIUM — Visual Polish / Consistency] Structural emojis used as UI icons (88 occurrences):** `🎓`, `💬`, `🖍`, `🔒`, `📄`, `🖼️`, `📊`, `📝` used as structural icons across `CertificateCards.tsx`, `ClassChatButton.tsx`, `MaterialsPanel.tsx`, `NoteFiles.tsx`, `SourcesPanel.tsx`, etc. Emojis render inconsistently across cheap Android versions and ignore design tokens; lightweight inline SVGs (1–2 KB total, zero network cost) would be token-driven and consistent.
6. **[MEDIUM — Branding Bug] Duplicate `<link rel="icon">` in `frontend/index.html:7,17`:** Line 7 sets `/logo.svg` (new HBCA shield), but line 17 still sets the legacy inline frieze SVG data URI, which overrides `/logo.svg` in browsers.
7. **[MEDIUM — Dark Mode] No user-facing theme toggle + dark-mode baobab SVG contrast:** `index.css:64` supports `data-color="light"` opt-out, but no UI control exists to toggle Light/Dark/System; `explorer.css:74` hardcodes light-mode hex `#5f5b51`/`#1f6b4f` in the empty-state baobab SVG with no dark-mode override.
8. **[LOW — Mobile Polish] Zero `safe-area-inset` handling & `overscroll-behavior`:** No `env(safe-area-inset-*)` padding for notched/gesture Android bars on sticky/full-height screens (`MeetingPage.tsx`), and no `overscroll-behavior: contain` on scrollable panes/whiteboard.
9. **[LOW — Design Tokens] Three-layer token documentation / minor hex leaks:** `index.css:169-182` (`.coursing`) and `pages/Graph.tsx:145-153` (fallback hexes) contain the only raw hex values outside `@theme`. No `MASTER.md` / formal component-state matrix exists yet.

## Changes Made
Implemented all 4 phases on `main` (4 commits ending at `708a1b0`):
- **Phase 1 (`e58cc2f`):** Removed duplicate legacy inline favicon in `frontend/index.html`; switched `Field` and `Textarea` in `ui.tsx` to React `useId()` and added `id`/`hint`/`error`/`aria-invalid`/`aria-describedby` parity to `Textarea`; added `active:` press states to all 4 `Button` variants; added `:root[data-color='dark']` + dark-mode baobab SVG override in `explorer.css`; added Light/Dark/System selector (`useColorChoice`/`setColorChoice`) in `useTheme.ts` and `ThemeChoiceField.tsx`.
- **Phase 2 (`2073032`):** Raised sub-44px `<button>` elements to `min-h-11` in `DiscussionsPanel.tsx`, `Graph.tsx`, `Notes.tsx`; bumped `NotebookShelf.tsx` icon grid spacing to `gap-2` (8px); added `overscroll-behavior: contain` to `Whiteboard.tsx`, `ChatPanel.tsx`, and `LessonNotes.tsx`.
- **Phase 3 (`ecf248f`):** Replaced 14–16 flat top tabs in `AppShell.tsx` with 4 primary destinations (`Today`, `Courses`, `Classes`, `Chat`) + grouped `More` disclosure (`Study`, `School`, `Office` for admins) with Escape/route-change close, unread badge surfacing, active secondary label, and `pb-[calc(2rem+env(safe-area-inset-bottom))]` on `<main>`. Updated `e2e/specs/reports.spec.ts` and `e2e/specs/notes-2.spec.ts` accordingly.
- **Phase 4 (`708a1b0`):** Created zero-dependency `frontend/src/components/Icon.tsx` (`currentColor`, 1.75px stroke, `aria-hidden="true"`), replaced structural emojis in `CertificateCards.tsx`, `ClassChatButton.tsx`, `MaterialsPanel.tsx`, `NoteFiles.tsx`, and `LessonHighlights.tsx`, and extracted `.coursing` masonry hex values into CSS custom properties in `frontend/src/index.css`.

## Verification
Verified in a clean `node:24-alpine` container (matching `ci.yml` and `frontend/Dockerfile`):
- `npm run lint` (`eslint .`): **PASS** (0 errors)
- `npm run typecheck` (`tsc -b`): **PASS** (0 errors)
- `npm run test:unit`: **PASS**
- `NODE_ENV=production npm run build`: **PASS** (10.29s)
- `npm run budget`: **PASS** — all 70 chunks within budget (`login path` 106.9 / 116.0 KB, `AuthedApp` 62.9 / 70.0 KB, `MeetingPage` 183.2 / 190.0 KB, `RichText` 133.2 / 140.0 KB).

## Follow-ups / Deferred
- Deploy `main` (`708a1b0`) to `hbca-vps` (blue/green) when ready to ship the UI/UX polish live.

## References
- Skills used: `ui-ux-pro-max`, `design-system`, `ui-styling`
- Repo files: `frontend/index.html`, `frontend/src/index.css`, `frontend/src/theme/explorer.css`, `frontend/src/components/AppShell.tsx`, `frontend/src/components/ui.tsx`

---

**Completed By:** Antigravity
**Duration:** ~10 minutes
