# Login Page `.coursing` Hero Panel Unreadable in Dark Mode (`text-paper` Inverted to `#121a17`)

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Production (`https://lms.hbca.tech/login`)
**Severity:** High
**Status:** Resolved

## Summary
On `https://lms.hbca.tech/login`, the left-hand `.coursing` dry-stone granite panel is always dark (`#2b3a33`–`#384942`), but its text used `text-paper`, `text-paper/75`, and `!text-paper/60`. In dark mode (`prefers-color-scheme: dark` or `data-color='dark'`), `--color-paper` flips from `#fbfaf7` to `#121a17` (near-black), dropping text contrast on `.coursing` to ~1.4:1 and making the hero heading and copy unreadable.

## Symptoms
- Opening `https://lms.hbca.tech/login` on a dark-mode device renders dark near-black text over the dark granite `.coursing` background.
- Even in light mode, `!text-paper/60` was borderline against `#384942`.

## Environment Details
- **Server/Host:** `hbca-vps` (`https://lms.hbca.tech/login`)
- **Services Affected:** `frontend` (`src/pages/Login.tsx`, `src/index.css`)
- **Related Components:** `.coursing`, `--color-paper` dark-mode token inversion
- **Time First Observed:** 2026-12-07 (reported live after Phase 7 deploy)

## Investigation Steps

### 1. Initial Diagnosis
Read `frontend/src/pages/Login.tsx` and grepped all usages of `.coursing` across `frontend/src/`.

### 2. Root Cause Analysis
- `.coursing` uses fixed dark masonry colors (`#2b3a33`–`#384942`) in both light and dark modes.
- `Login.tsx:41-48` styled text inside `.coursing` with `text-paper`, `text-paper/75`, and `!text-paper/60`.
- `index.css` inverts `--color-paper` to `#121a17` in dark mode, collapsing contrast on any fixed-dark surface that uses `text-paper`.

### 3. Key Findings
- `Login.tsx` is the only file using `.coursing`.
- `Register.tsx` uses `bg-paper`/`text-ink` and is unaffected.

## Root Cause
Semantic surface-adaptive text token (`text-paper`) was used on a surface (`.coursing`) that never inverts between light and dark themes.

## Prevention / Rule
**Guardrail:** Never use theme-inverting tokens (`text-paper`, `text-ink`) on fixed-luminance surfaces (like `.coursing` or photo overlays); always pair fixed surfaces with dedicated non-inverting `on-*` tokens (`--color-on-stone`, `--color-on-stone-muted`) verified at ≥4.5:1 in both themes.

Separating fixed-surface text tokens from adaptive page tokens prevents dark-mode token inversions from breaking contrast on hero/media panels.

## Solution

### Immediate Fix
In commit `a5fdc7f` on `main`:
- Added non-inverting `--color-on-stone: #fbfaf7` (9.3:1 on `#384942`) and `--color-on-stone-muted: #d6d2c7` (6.4:1 on `#384942`) in `frontend/src/index.css` and set `color: var(--color-on-stone)` on `.coursing`.
- Updated `frontend/src/pages/Login.tsx` to use `text-[var(--color-on-stone)]` and `text-[var(--color-on-stone-muted)]` inside `.coursing`, and explicit `bg-paper text-ink` on the login layout root.
- Deployed `sha-a5fdc7f` to `blue` on `hbca-vps` and cut over `green` → `blue`.

### Long-term Fix
Include `/login` in `e2e/specs/dark-mode.spec.ts` contrast assertions.

## Prevention
- [x] Code changes required (`frontend/src/index.css`, `frontend/src/pages/Login.tsx` in `a5fdc7f`)
- [ ] Add `/login` `.coursing` contrast check to `e2e/specs/dark-mode.spec.ts`

## Related Issues
- `reports/HBCA-2026-12-07-ui-ux-pro-max-design-system-audit.md`

## References
- `restk-solutions/hbcaClassroom@a5fdc7f`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~5 minutes
