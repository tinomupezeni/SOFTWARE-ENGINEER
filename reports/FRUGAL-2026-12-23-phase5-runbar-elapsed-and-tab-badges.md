# Phase 5: elapsed-pass timer and real fact-count tab badges (mockup-inspired, data-grounded)

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build (small addition between Phase 5 steps 3 and 4)
**Status:** Completed

## Summary
The user shared a Gemini-generated mockup image of a "Frugal Scout"
pipeline UI, asking to adopt its design. Compared it against what Phase 5
steps 1-3 had already built (pipeline stepper, Tool Lanes, Live Terminal,
Run Bar all matched already), identified two elements the mockup showed
that were genuinely missing and could be built from real data — an
elapsed-pass timer and per-tab fact-count badges — and explicitly
declined to copy the mockup's fabricated elements (CPU%, network rps,
Docker container ID, a numeric progress bar, and placeholder CVE/log
text), since Frugal's runner doesn't expose any of that and inventing it
would violate the project's running practice of only ever showing real
field values in the UI.

## Context / Trigger
User pasted the mockup image with "check out @Gemini", then after a
comparison was given, said "yes adopt that design from the image" —
confirming the two concretely-identified additions (elapsed timer,
tab badges), not a request to rebuild the mockup wholesale.

## Scope
**Included:**
- `RunBar`: an `elapsed MM:SS` readout, amber, shown only while a pass
  reported active by `CockpitView`'s own run-click handler is in
  flight, ticking via a 1-second interval reset at pass start.
- Real fact-count badges on three Scout pipeline tabs: Evidence graph
  (open incident count), Hypotheses (open friction-signal count), Report
  (count of open incidents with a real `last_verified_at`) — all three
  numbers come from existing endpoints already used elsewhere
  (`getIncidents`, `listUpgrades`), fetched once at the `App` level and
  refreshed on the same triggers the Run Bar already uses (pass
  completion, incident WebSocket events).

**Explicitly excluded (named to the user before building):**
- CPU%, network rps, a numeric progress bar, Docker container ID — none
  of these are tracked by Frugal's sandbox/runner today, and a
  determinate progress percentage isn't computable for an open-ended
  probe pass.
- The mockup's placeholder terminal content (a specific CVE ID,
  specific fabricated endpoint/anomaly lines) — illustrative text from
  the image generator, never treated as something to reproduce.
- A Kill Switch / Pause control — raised as a separate open question in
  the prior turn (needs the blocking CLI subprocess call to become
  cancellable, which `cli_bridge.run_cli` doesn't support today); not
  part of this adoption, left for a future decision.

## Method
Read the mockup as a reference for layout/information density, not as a
literal spec — cross-checked every element in it against what Frugal's
backend can actually report before deciding whether to build it. Elements
with a real backing field were built; elements that would require
fabricating numbers were named explicitly and left out, consistent with
the project's running principle (reinforced repeatedly since Phase 2)
that nothing in the UI shows a value the backend hasn't actually
produced.

## Decisions & Findings
- The elapsed timer is client-side wall-clock time since the "Run pass"
  button was clicked (`passActive` going true), not a value read from
  the server — acceptable because it's describing "how long this
  browser tab has been waiting," which is honestly what it is, not a
  claimed server-side measurement.
- Tab badges reuse data three views already fetch independently
  (`EvidenceView`, `HypothesesView`, `IncidentsView`) rather than
  introducing a new aggregate endpoint — a second, lighter fetch at the
  `App` level was judged simpler and lower-risk than threading a shared
  count state down through three separate view components.

## Changes Made
- `web/src/components/RunBar.tsx` — elapsed-time tracking and display.
- `web/src/App.tsx` — `BadgeCounts` state, fetched via existing
  `getIncidents`/`listUpgrades` calls, rendered as a small pill next to
  each relevant tab label.

## Verification
- `npm run build` — clean.
- Headless-Chromium (Playwright, installed temporarily per the session's
  established pattern, removed afterward): triggered a real pass through
  the browser and confirmed the Run Bar showed a genuinely incrementing
  `elapsed 00:02` while "pass in flight," and the tab rail showed real
  counts (`Evidence graph · 2`, `Hypotheses · 5`, `Report · 2`) matching
  the actual open-incident and friction-signal data. Playwright
  uninstalled again afterward.

## Follow-ups / Deferred
- Kill Switch / Pause — needs the subprocess call made cancellable;
  separate decision, not attempted here.
- Phase 5 step 4 (the Hypothesis Engine) remains the last undone step of
  the original plan.

## References
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase5-step3-live-evidence-facts.md`
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** Small addition within the same session as Phase 5 steps 1-3.
