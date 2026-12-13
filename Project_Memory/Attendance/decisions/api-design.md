# Attendance — API Design Decisions

**Last updated:** 2026-12-13

## HikVision terminals reuse `employee_devices`/`public_key_spki` instead of a schema migration

**Chose:** Model a HikVision fingerprint terminal as an `employee_devices`
row with `device_type='HIKVISION_TERMINAL'`, and store the terminal's own
self-reported identifier (IP address, or serial/device name as fallback)
in the `public_key_spki` column — a column that normally holds a mobile
device's ECDSA public key.

**Alternatives considered:** A dedicated `hikvision_terminals` table with
its own identifier column, or a generic `device_identifier` column added
to `employee_devices`.

**Why:** The equipment/integration brief this was scoped against
(`docs/integrations/hikvision-fingerprint-terminals-brief.pdf` in the
project repo) explicitly states "no structural change to the existing
database — just a new event source." A terminal has no ECDSA keypair to
put in that column anyway (it isn't a signing identity, it's a trusted-LAN
device whose own local fingerprint match is the thing being trusted), so
reusing the column as a free-text identifier cost nothing structurally.
Punches are written as ordinary `attendance_events` rows
(`verification_status=VERIFIED`, `confidence_score=1.0`,
`cryptographic_signature=f"HIKVISION_TERMINAL:{identifier}"` as a
provenance marker, not an actual signature) so the dashboard/ledger don't
need new code paths to display them.

**Still valid as of:** 2026-12-13, pilot scope (1–3 sites). Revisit if
terminal count/scale grows enough that overloading `public_key_spki`'s
semantics becomes confusing, or if a terminal ever needs more metadata
than a bare identifier (e.g. per-terminal shared secret instead of one
global `HIKVISION_WEBHOOK_TOKEN` env var).
