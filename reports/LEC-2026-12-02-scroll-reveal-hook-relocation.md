# Scroll reveal: relocate useReveal and extend it to slide in and out

**Date:** 2026-12-02
**Project:** LEC Biotec (`lec-biotech-ascend`)
**Type:** Refactor + Feature
**Status:** Completed

## Summary

Added a genuine slide-in-and-out scroll reveal to the catalogue grid, the
catalogue/sector landing header, and cart line items, and relocated the
reusable `useReveal` hook out of `features/marketing` into a neutral
`src/hooks/` so those non-marketing features could use it without reaching
into the marketing feature folder. Shipped as LEC-109, PR #72 (open, not
merged), branch `winston/LEC-109-scroll-reveal-effect`.

## Context / Trigger

ProjectFlow task `ee58b02c-03c7-47ef-979b-3408d96a3ae1` ("Add a Slide-In and
Slide-Out Effect"): visitors should see a slide-in/slide-out animation while
scrolling. The user's original style reference, medcraftsupplies.org,
returned HTTP 429 when fetched and could not be used for visual direction, so
the work followed the project's own already-established reveal convention
(`useReveal`, backed by framer-motion's `useInView`/`useReducedMotion`)
instead of guessing at an unseen external site.

Prior investigation (carried into this session) had already established:
marketing sections use `useReveal` with `once: true` (slide in once, stay),
and twelve catalogue/cart/checkout files had zero scroll-reveal at all.

## Scope

**In scope:** relocating `useReveal`; extending it with a `once: false`
path that genuinely reverses; applying it to `ProductCard` (catalogue grid),
`CatalogueLanding` (category/sector header), and `CartLines`' `LineRow`
(cart drawer + cart page).

**Explicitly excluded:** the other ~19 bare catalogue/cart/checkout files
(`CataloguePage`'s facet panel, `AddToCart`, `CartButton`, `CartDrawer`,
`CartPage` itself, all of `features/checkout`). These were judged not to be
what a visitor scrolls past in the same way a product grid or a cart's line
list is — the task explicitly asked not to "boil the ocean" across all 22
bare files in one PR. A follow-up can extend the same `useReveal`/
`revealClass` pair to checkout once there's a concrete surface to apply it
to (the checkout forms are mostly single-screen, not scroll-heavy).

Also excluded: writing an ADR for the hook relocation. It's a mechanical
import-path move with no decision likely to be re-argued later, so it didn't
meet the bar in `docs/decisions/README.md` ("one file per decision that
would otherwise be re-argued").

## Method

1. Confirmed `useReveal`'s current location and every import site with
   `grep -rn "useReveal"` before moving anything, rather than trusting the
   prior session's notes at face value.
2. `git mv` the file to `src/hooks/useReveal.ts` to preserve history, then
   updated each of the 11 import sites with `sed` (checked with a second
   grep that no old import path remained).
3. Added `revealClass()` to the relocated hook: a plain Tailwind class
   toggle (`opacity`/`translate-y` only) driven by the hook's existing
   `isInView`/`still`, instead of introducing framer-motion into the
   catalogue/cart components. Reasoning: a product grid can hold dozens of
   cards, and a per-card framer-motion instance is unnecessary overhead
   when a CSS transition does the same compositor-only job — see Mobile
   Performance below.
4. TDD: for each of the three surfaces, wrote a failing test first by
   mocking `@/hooks/useReveal` to return controlled `isInView`/`still`
   values (the global `IntersectionObserver` stub in `src/test/setup.ts`
   always reports "intersecting", so it can't produce the "scrolled past"
   state on its own — mocking the hook directly was the only way to
   exercise the out-of-view branch under jsdom). Then implemented until
   green.
5. Ran the full `npm run verify` gate before opening the PR.

## Decisions & Findings

- **Hook relocation, not a marketing re-export.** The task's own framing
  preferred this and it matched the codebase's layering conventions
  (nothing else in `apps/storefront` reaches across feature folders for a
  hook). Low risk: a pure import-path change, same 11 call sites, same
  default behavior.
- **`once: false` only where it changes meaning.** The nine marketing
  sections keep `once: true` deliberately — they're designed to reveal once
  and stay, and changing that would alter established, tested behavior
  outside this task's scope. Only the three new surfaces use `once: false`.
- **CSS classes over framer-motion for the new surfaces.** Framer-motion is
  already a dependency and already used for the "in" direction on
  marketing, but adding a `motion.*` wrapper with animated motion values to
  every catalogue card would scale badly on a 50+ item grid on a low-end
  phone. A Tailwind `transition-[opacity,transform]` toggle keyed off the
  same `IntersectionObserver`-backed `isInView` gets the same visual
  result at near-zero marginal JS cost per card.
- **Per-card stagger capped at `index % 6`.** Natural `IntersectionObserver`
  per-card margins already stagger reveals during a real scroll (cards
  cross the threshold at different times), but a fast scroll can still drop
  several cards into view in the same frame; a small capped delay
  (max ~300ms) smooths that without queuing an unbounded delay on a long
  shelf.
- **No new bug found or fixed in this session** — this is feature work, not
  a defect; no separate bug-log entry was warranted per the global logging
  rule.

## Changes Made

- Moved: `apps/storefront/src/features/marketing/useReveal.ts` →
  `apps/storefront/src/hooks/useReveal.ts` (added `revealClass()` export).
- Updated imports in: `ProductsShowcase.tsx`, `HeroSection.tsx`,
  `SectorsSection.tsx`, `CtaSection.tsx`, `IntroSection.tsx`,
  `DifferentiatorsSection.tsx`, `StemSection.tsx`, `TestimonialsSection.tsx`,
  `TrustBar.tsx`, `useSlideRotation.ts`, `Footer.tsx`.
- Implemented reveal in: `apps/storefront/src/features/catalogue/ProductCard.tsx`
  (new `index` prop for stagger), `CataloguePage.tsx` and `ShopGrid.tsx`
  (pass `index` into `ProductCard`), `CatalogueLanding.tsx`,
  `apps/storefront/src/features/cart/CartLines.tsx` (`LineRow`).
- Tests added/extended: `shop-card.test.tsx`, `landing.test.tsx`,
  `cart.test.tsx` — happy (in view), failure (slid out), empty (empty
  cart), boundary (reduced motion), per surface.
- PR: https://github.com/winstonjthinker/lec-biotech-ascend/pull/72
  (open, not merged, not self-reviewed/merged per process).

## Verification

```
VERIFICATION REPORT
==================
Build:     PASS
Types:     PASS (0 errors)
Lint:      PASS
Tests:     PASS (284/284 storefront + 11/11 api-client)
Security:  PASS (secret scan, content gate, ui-text gate)
Diff:      AUDITED
```

`npm run verify` run in full (lint, types, unit, build, secret scan,
content gate) — all green, ending in exit code 0.

Mobile performance was checked by reasoning rather than a live profiling
run (no device lab / Lighthouse harness was available in this session):
only `opacity`/`transform` are animated (compositor-only, never triggers
layout or paint of surrounding content), no framer-motion instance is
created per card, and each card/line's own `IntersectionObserver` means
reveal work is spread across the scroll rather than firing for an entire
grid at once.

## Follow-ups / Deferred

- Extend the same `revealClass`/`useReveal` pair to the remaining bare
  checkout surfaces (`AddressForm`, `PayPanel`, `OrderTimeline`, etc.) once
  there's a concrete scroll-heavy surface to justify it — deferred, not
  forgotten.
- No live/RUM mobile performance measurement was taken; if a later session
  has access to a real low-end device or a Lighthouse CI run, it's worth
  confirming the reasoning above against measured numbers.

## References

- ProjectFlow task: `ee58b02c-03c7-47ef-979b-3408d96a3ae1`.
- PR: https://github.com/winstonjthinker/lec-biotech-ascend/pull/72
- Project memory: `Project_Memory/LEC/MAIN.md` (updated same session).
- No related bug-log entry — none was found or fixed in this session.

---

**Completed By:** Claude (agent session)
**Duration:** Single session, 2026-12-02
