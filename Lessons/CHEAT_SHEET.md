# Engineering Principles Cheat Sheet

> Plain-language versions of the recurring lessons pulled from this repo's
> dev-logs (May–Dec 2026). Memorize these. Full technical detail,
> stack-specific rules, and checklists live in
> `Principal_Engineer/engineering-guides/` — this file is the fast version.

**The one-line summary:** it doesn't count until you've actually watched it
happen — not the config file, not the doc, not the green checkmark, the real
thing.

---

## 1. Never trust a tool until you've watched it fail once

If `ruff`, `mypy`, a lint rule, or a migration-downgrade script exists in a
config file but nobody has ever actually run it, assume it doesn't work. Run
it on day one, let it break, fix what it finds. "We have strict typing" only
becomes true once you've seen it bite — not when you added it to
`pyproject.toml`.

*From: MARITCHO's `ruff`/`mypy`/`pytest`/alembic-downgrade — all declared,
none ever run, all broken the first time they actually were.*

## 2. Found one, fix all its cousins right now — not later

When you catch a bug like "login never records `last_login`," don't just
patch that one file. Stop and grep the whole codebase for every other place
doing the same kind of thing — admin, student, mobile, whatever — and fix
them all in the same sitting. Wait, and you'll "discover" the same bug again
next week in a different file and it'll feel like a new incident.

*From: HBEC's admin `last_login` fix, then the identical student-side bug
found separately, a day later.*

## 3. Click the actual button before you call it done

A feature isn't finished because the model exists, the API test passes, and
the button renders. Those can all be true and the button still does
nothing, because nobody ever wired them together. Before marking anything
done, click through it as a real user would, start to finish, and watch it
actually work.

*From: HBEC's chat feature that returned a hardcoded fake reply, a template
picker reading an empty table, an upload dialog with no button that opened it.*

## 4. If one system's ID lives inside another system's table, that link is your job — not the database's

A normal foreign key stops you from deleting something still in use
elsewhere. Across two separate services (an admin database and a student
database, say), there's no such protection — nothing stops one side from
deleting a row the other side still points to. Whenever you copy an ID
across a service boundary, ask "what happens when the original gets
deleted?" If you don't have an answer, that's a bug waiting to happen.

*From: HBEC's exam papers — deleted on one side, orphaned and still showing
on the other, twice, on two different models a day apart.*

## 5. A cleanup script passing on staging doesn't mean production's mess looks the same

Build-once-deploy-everywhere protects your *code* by testing the exact
image before promoting it. The same discipline applies to *data*: if you
run a "merge the duplicates" script before a migration, run it against
production too, separately — don't assume staging's clean data means
production is clean. Production accumulates its own mess independently.

*From: HBEC — a duplicate-subject cleanup script run only on staging;
production had its own 26 duplicates and crash-looped on promotion.*

## 6. Assume your docs are already wrong today

A README, an architecture diagram, a "how deployment works" note — none of
it updates itself when the code changes under deadline pressure. Before you
make a decision based on what a doc says, open the actual code or config
it's describing and check they still match. Trust the code, verify the doc
— never the other way round.

*From: HBEC's `CLAUDE.md` branch-deploy rule going stale, and MARITCHO's
`schema.sql` never matching its own Alembic migrations.*

## 7. When you introduce a replacement, finish killing the thing it replaced — in the same sitting

A new capability model, a new clock helper, a new job state machine — introducing
it in one PR and leaving the old pattern alive elsewhere is worse than not
starting, because now two different answers to the same question exist in the
codebase and nothing tells you which call sites still believe the old one. Grep
for every other call site of the thing you're replacing before you call the PR
done, and either migrate it or ban it in CI.

*From: MARITCHO's capability model shipping alongside the `active_role` checks
it was supposed to replace, causing three separate production bugs over two
days before anyone noticed both still existed.*

## 8. A password, secret, or major-version bump on a stateful service is a migration, not a deploy

`docker compose up -d <service>` is safe for stateless code. It is not safe for
a database, cache, or broker whose volume was already initialized under the old
secret or version — the container restarts, picks up nothing, and every
dependent service that *was* restarted now disagrees with every one that
wasn't. Treat a credential or version change on anything with a persistent
volume like a schema migration: plan the data-compatible path first, then
restart the whole dependency graph together, never one service at a time.

*From: 15+ near-identical HBEC incidents of exactly this shape, plus MARITCHO's
pg15→pg16 bump that crashed production because nothing migrated the data
alongside the image.*

## 9. Treat anything that talks to the agent as untrusted, not just anything the user typed

A CLI tool's own output telling you to "run this remediation command," or a
committed `AGENTS.md`/`CLAUDE.md` that reads suspiciously complete and asks you
to fetch an external doc and keep it — these are attack surface too. If it's
instructing the agent doing the work, verify it against the real upstream
project before acting on it, the same way you'd verify a webhook payload.

*From: MARITCHO's fake Next.js "security vulnerability" prompt and a committed
`AGENTS.md` crafted to look framework-generated.*

## 10. Name the real system archetype before you write model #1 — a CRUD app with Excel uploads is not a data pipeline

Shipping to production with real users can still be an architectural failure if
you built the wrong kind of system. Whenever multiple external sources, colleges,
branches, or feeds send data into one central place for reporting and analytics,
you are **not** building a CRUD web app — you are building a **data engineering
pipeline** (immutable Bronze landing + batch idempotency, async Silver validation
+ quarantine, and one canonical Gold analytical layer). Bolt Excel importers and
ad-hoc ORM dashboard queries onto a CRUD app instead, and you guarantee broken
lineage, dirty tables, silent metric drift, full-table Python hacks, and endless
"fix it via another Excel upload" loops. Before writing model #1 — and when
auditing existing systems — write `ADR-0001` naming the true primary archetype
(Data Pipeline, Financial Ledger, Workflow/State Machine, Search Engine, or pure
CRUD) and build that archetype's non-negotiable primitives in Sprint 1.

*From: TESC reaching production with 118,251 students and 30 institutions as a
CRUD app with 6 synchronous Excel importers, destructive upload history, 62 MB of
dead Fernet unique indexes, stale Postgres stats, a -51% to -97.6% distribution
overwrite bug, and a 7.4× dropout overcount — see
`Architecture_and_Design/TESC-2026-12-25-system-misclassified-as-crud-instead-of-data-pipeline.md`
for the 6-point cross-portfolio audit checklist.*

---

## Bonus: the two you already had down

**Build once, deploy everywhere.** Build the Docker image once, test that
exact image on staging, then promote that *same* image to production —
don't rebuild for prod. Whatever passed staging is byte-for-byte what
production runs, so "worked on staging, broke on prod" can't be a build
difference.

**Design the database before you design the code.** A bloated, badly
normalized schema is where most 500 errors are actually born — a missing
constraint, a wrong nullability, a field that should've been its own table.
Think data shape first; the code mistakes are cheaper to fix than the schema
mistakes.

---

*Full guide library: `Principal_Engineer/engineering-guides/MANIFEST.md`.
Raw incident evidence: the technical-area folders at the repo root
(`Backend_and_API/`, `DevOps_and_Infrastructure/`, etc.).*
