# 2026-12-07 — Sprint commitments feature completed; Project_Memory/ProjectFlow created

**What changed:** The in-progress "sprint commitments" feature (daily task
commitment + witness confirmation + weekly review, built ~2026-11-03) was
finished: sidebar nav links for "Today" and "Sprint Review" were added
(previously unreachable except by typing the URL), the 4 new notification
types got icons/colors in `NotificationPanel.tsx`, and a full backend test
suite (12 tests) was written for the `sprints` app, which previously had
none. Full backend suite (184 tests) and frontend build/typecheck both
pass. Also created this `Project_Memory/ProjectFlow/` folder, which didn't
exist before this session despite ProjectFlow already having years of
bug-log/report history.

**Why:** User asked "is it completed the sprint thing" and then "let's
finish it up" after a session reviewing uncommitted work in both repos.
The `Project_Memory/ProjectFlow/` gap was noticed and fixed per the global
per-project-memory rule (should exist from the first session an agent
works in a tracked project).

**Which files this updated:** `MAIN.md` (current state), new
`architecture/system-architecture.md` (notification-type-add pattern,
directly relevant to the next planned feature).

**Report:** see
`../../reports/ProjectFlow-2026-12-07-sprint-commitments-feature-completion.md`
for full detail (scope, method, verification).
