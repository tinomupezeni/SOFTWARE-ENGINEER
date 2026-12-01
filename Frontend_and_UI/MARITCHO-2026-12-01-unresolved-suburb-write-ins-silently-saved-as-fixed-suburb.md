# Unresolved Suburb Write-Ins Silently Saved as a Fixed, Unrelated Suburb

**Date:** 2026-12-01
**Project:** MARITCHO
**Environment:** Development (symptom reported from production usage)
**Severity:** High
**Status:** Resolved

## Summary
On web, posting a job with a typed-in suburb that didn't closely resemble
any known suburb silently saved the job under an arbitrary, unrelated
suburb instead of the one the user actually meant — reported directly by a
user ("It's still saving as Entumbane"), regardless of what they actually
typed.

## Symptoms
- A user types a suburb into the "Where is the job?" combobox that doesn't
  match (or closely resemble) a known suburb; the job gets created under a
  different, unrelated suburb with no warning, silently mis-locating the
  job for worker matching/distance-banding.

## Environment Details
- **Server/Host:** N/A (frontend-only)
- **Services Affected:** `frontend/src/core/format/suburbs.ts`
  (`resolveSuburbForJob`), `frontend/src/features/jobs/PostJobScreen.tsx`
- **Related Components:** "Where is the job?" location sheet / suburb
  combobox (`LocationSheet.tsx`); mobile is unaffected — its suburb field is
  a strict dropdown with no free-text write-in path.
- **Time First Observed:** User report, 2026-11-30 (predates the nationwide
  suburb-coverage rollout the same day the fix landed, 2026-12-01).

## Investigation Steps

### 1. Initial Diagnosis
Traced `resolveSuburbForJob` (`core/format/suburbs.ts`), the function
`PostJobScreen.submit()` calls to turn whatever's in the suburb field into a
value that satisfies the backend's `jobs.suburb` FK-to-`suburbs.name`
constraint.

### 2. Root Cause Analysis
```ts
const fallback =
  predictSuburb(cleanSuburb, availableSuburbs) ?? availableSuburbs[0] ?? "Hillside";
```
When the typed suburb has no exact match *and* no fuzzy match at all
(`predictSuburb` returns `null` — `suburbMatchScore` found zero resemblance
via prefix/substring/edit-distance/subsequence against every known suburb),
the code fell back to `availableSuburbs[0]`: whichever suburb happened to
sort first alphabetically in whatever list was loaded at that moment — not
anything derived from what the user typed. With the (then-current)
6-suburb Bulawayo pilot list (`DEFAULT_SUBURBS`, alphabetically
Entumbane/Hillside/Kumalo/Luveve/Njube/Nkulumane), that first entry is
literally `"Entumbane"` — matching the user's report exactly. Any suburb
outside Bulawayo (or any typo beyond the matcher's loose thresholds) would
silently save as "Entumbane" regardless of what was actually typed.

### 3. Key Findings
- Confirmed via `core/format/suburbs.test.ts`: the existing test for this
  function (`resolveSuburbForJob("Burnside", ...)`) only asserted
  `DEFAULT_SUBURBS.toContain(custom.suburb)` — a weak assertion that passed
  even though "Burnside" bears no resemblance to any of the 6 pilot suburbs,
  masking exactly this bug instead of catching it.
- Mobile's suburb field (`post_job_page.dart`) is a strict dropdown with no
  write-in/fuzzy-resolution path, so it was never exposed to this bug.

## Root Cause
`resolveSuburbForJob`'s design (always resolve a write-in to *some* known
suburb, to satisfy the backend FK, preserving the typed text in `address`)
is reasonable for close typos, but its last-resort fallback — when nothing
resembles the input at all — picked an arbitrary list-ordering artifact
instead of surfacing "we don't recognize this" to the caller.

## Prevention / Rule
**Guardrail:** `resolveSuburbForJob` now returns an explicit
`isKnownSuburb: boolean` instead of always returning a (possibly
fabricated) suburb. `PostJobScreen.submit()` checks it and blocks submission
with a clear error ("We don't recognize... Pick one from the list...")
instead of posting. Any future caller of `resolveSuburbForJob` is forced by
the return type to handle the unresolved case rather than silently trusting
`suburb` — the type itself is the guardrail, not a convention to remember.
A regression test in `suburbs.test.ts` asserts the unresolved case is never
silently resolved to a fixed suburb.

## Solution

### Immediate Fix
```ts
// frontend/src/core/format/suburbs.ts
- const fallback =
-   predictSuburb(cleanSuburb, availableSuburbs) ?? availableSuburbs[0] ?? "Hillside";
- ...
- return { suburb: fallback, address: combinedAddress };
+ const prediction = predictSuburb(cleanSuburb, availableSuburbs);
+ if (prediction === null) {
+   return { suburb: cleanSuburb, address: cleanAddress, isKnownSuburb: false };
+ }
+ ...
+ return { suburb: prediction, address: combinedAddress, isKnownSuburb: true };
```
```ts
// frontend/src/features/jobs/PostJobScreen.tsx
const resolvedLocation = resolveSuburbForJob(location.suburb, location.address, allSuburbs);
if (!resolvedLocation.isKnownSuburb) {
  setFormError(`We don't recognize "${location.suburb}" as a suburb. Pick one from the list, or use your current location.`);
  return;
}
```

### Long-term Fix
None needed beyond the above. The nationwide suburb-coverage rollout the
same day (ADR-012) independently reduces how often this path is hit at all,
since most real Zimbabwean suburb names now have an exact or close match —
but the fallback itself needed fixing regardless, since it would otherwise
still silently mis-resolve any typo/misspelling/unlisted place outside the
expanded ~2,100-row set.

## Prevention
- [ ] Configuration changes needed — no
- [ ] Monitoring/alerts to add — no
- [x] Documentation to update — none beyond this entry
- [x] Code changes required — done (see above)
- [x] Test added: `suburbs.test.ts` — "flags a suburb that doesn't resemble
      any known suburb instead of silently substituting one" (explicitly
      asserts the result is not `"Entumbane"`), plus strengthened the
      existing close-typo test (`"Hilsyde"` → `"Hillside"`) which the old,
      weaker assertion had let slip past.

## Related Issues
- `docs/architecture/adr/012-nationwide-suburbs-from-geonames.md` (reduces
  how often this path is reached, doesn't replace this fix)

## References
- `frontend/src/core/format/suburbs.ts`
- `frontend/src/features/jobs/PostJobScreen.tsx`
- `frontend/src/core/format/suburbs.test.ts`

---

**Resolved By:** tinomupezeni (with Claude)
**Time to Resolution:** Same day as report (reported 2026-11-30, fixed 2026-12-01).
