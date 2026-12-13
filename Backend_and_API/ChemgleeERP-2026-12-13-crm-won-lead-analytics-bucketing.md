# CRM analytics bucketed Won leads by the wrong date, dropping some entirely

**Date:** 2026-12-13
**Project:** ChemgleeERP
**Environment:** Development (found during PR #10 code review)
**Severity:** Medium
**Status:** Resolved

## Summary
`crm_analytics`'s win/loss trend chart keyed the "won" bucket off `close_date`
— an expected-close estimate set once at lead creation and never updated —
instead of when the lead was actually marked Won. A lead won months after its
original estimate landed in the wrong month, and any Won lead with no
`close_date` set was silently dropped from the chart.

## Symptoms
- CRM win-rate trend chart under/over-counted won leads for a given month.
- Leads won without ever having a `close_date` didn't appear in the chart at all.

## Environment Details
- **Server/Host:** Development
- **Services Affected:** `apps.crm.selectors.analytics.crm_analytics`
- **Related Components:** `apps.crm.models.Lead`, `apps.crm.services.leads.move_lead_stage`
- **Time First Observed:** During `/code-review high --comment` pass on PR #10

## Investigation Steps

### 1. Initial Diagnosis
Code-review skill flagged the bucketing logic as suspicious: it used
`close_date` for the "won" trend bucket while using `lost_at` for the "lost"
bucket — an inconsistency between two code paths that should mirror each other.

### 2. Root Cause Analysis
`Lead` had a `lost_at` timestamp set in `move_lead_stage` whenever a lead moved
to `Lost`, but no equivalent `won_at` timestamp for `Won`. The analytics
selector fell back to `close_date`, a field set once at lead creation as a
sales estimate and never touched again.

### 3. Key Findings
- `close_date` is user-entered and static; it has no relationship to when a
  stage transition actually happened.
- The "lost" bucket already had the correct pattern (`lost_at`); "won" just
  never got the equivalent field.

## Root Cause
Missing `won_at` field — `Won` transitions had no timestamp of their own, so
the selector used an unrelated estimate field as a stand-in.

## Prevention / Rule
**Guardrail:** every stage-transition selector that buckets by "when X
happened" must read a timestamp set by the transition itself (e.g.
`won_at`/`lost_at`), never a estimate/target field (`close_date`) set earlier
in the record's life. Code review for new analytics selectors should check
each trend series against the model for a dedicated transition timestamp.

Mirroring an existing sibling field (`lost_at`) for the counterpart state
(`won_at`) closes this specific gap because it makes the two trend series
symmetric by construction.

## Solution

### Immediate Fix
Added `Lead.won_at` (`DateTimeField`, nullable), set it in `move_lead_stage`
alongside the existing `lost_at` assignment, and changed `crm_analytics` to
bucket "won" by `won_at` and "lost" by `lost_at` symmetrically, instead of
`close_date`.

```python
lead.lost_at = timezone.now() if stage == "Lost" else None
lead.won_at = timezone.now() if stage == "Won" else None
```

Migration: `backend/apps/crm/migrations/0008_lead_won_at.py`.

### Long-term Fix
None needed beyond the field addition — this closes the gap completely.

## Prevention
- [x] Code changes required (done, see above)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Found during PR #10 review (`winstonjthinker/ChemgleeERP#10`), merged `2dceb02`.

## References
- Commit `e4bc664` on `experimental`.
- `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md`

---

**Resolved By:** Claude Sonnet 5 (Claude Code)
**Time to Resolution:** Same session as found
