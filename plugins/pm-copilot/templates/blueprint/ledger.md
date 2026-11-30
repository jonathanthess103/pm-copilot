# Blueprint ledger

One row per opportunity that has a deal Blueprint. This file holds no deal facts: only where each Blueprint lives and its state. Deal facts live in each Blueprint.

## Rules
- **No row means no Blueprint.** Skills never search Drive for one.
- **One row per opp, never deleted.** A closed opp keeps its row with status closed-won or closed-lost.
- **Status values:** `active`, `closed-won`, `closed-lost`. One `active` row per account at a time.
- **Per-source high-water marks are not here.** Each is the newest row of that type in the deal's `Router.md` source roadmap.

## Who writes what

| Skill | Writes |
|---|---|
| `blueprint-create` | Adds the row: active, v0, then v1 when starting facts are approved |
| `blueprint-update`, `blueprint-onboard`, `blueprint-newopp` | Blueprint version on each new version; Last updated whenever he worked the deal in a session, version or not (`blueprint-sweep` never sets it) |
| `blueprint-template` (apply-to-all pass), `blueprint-update` step 2 ("update this") | Template version |
| `blueprint-closeout` | Status |

## Who reads it
`blueprint-read`, `blueprint-sweep` (sweeps active rows updated within 60 days and names the other active rows as not swept), morning-brief and weekly-prep (skip every Blueprint step when there are no active rows), self-improvement Phase 1C, memory-keeper's deal-fact capture.

## Ledger

Path is relative to `{{deal_folder_root}}` (value in `memory/day-to-day/blueprints-setup.md`).

| Path | Blueprint version | Last updated | Template version | Status |
|---|---|---|---|---|
