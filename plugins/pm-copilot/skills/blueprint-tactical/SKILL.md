---
name: blueprint-tactical
description: Move work between a deal Blueprint and the Tactical task board. Push creates Tactical rows from task drafts the user approved in an Update or Onboard review, following the card rules. Reverse sync snapshots the deal's rows, finds tasks newly Done, opens the channel its wording points to for evidence, and proposes Timeline outcomes for approval. Use when Update or Onboard hand off approved tasks, or when the user says "sync tasks for <deal>".
---

# Blueprint Tactical

**Triggers:** called by Update and Onboard (push, after approval); "sync tasks for <deal>" (reverse sync, on request only).

**Reads:** the router's `Deal` value, `memory/day-to-day/tactical.md` (schema and card rules), Tactical rows filtered by `Deal` with full page bodies, the newest `tactical` snapshot.

**Rules**
- Task drafts in an approval list show the proposed `Name`, `Due Date` and one-line `Description`, so the card is approved as it will look.
- A Done status is not proof of the outcome. Open the channel the task's own wording points to (Gmail for an email, Slack for a message or post, Calendar for an invite or meeting) and save the evidence as a source; if the wording points to none, or the channel holds no evidence, ask the user to confirm, and save the answer as a `chat` source. Say which channel was opened.
- Follow every card rule in the task-board schema file, including multi-step patterns defined there.

**Push**

| # | Step | Writes |
|---|---|---|
| 1 | Take the approved task drafts | |
| 2 | Skip any already covered by an open row for the deal; read the full page body of every open row first, never just the properties; say which were skipped | |
| 3 | Create each row: `Name`, `Status` Not Started, `Due Date` (always), `Category/Deal` Deal, `Deal` from the router, `Description` with the one-line source and a Drive link to the source file. `Urgency`, `Importance` and `Time (min)` left for you | Tactical |
| 4 | Report each new row by title with its link | |

**Reverse sync**

| # | Step | Writes |
|---|---|---|
| 1 | Read the deal's rows and find the newly Done ones: Done now and not Done in the newest snapshot. A row missing from that snapshot was created after it, so it counts if it is Done now. No snapshot yet (first sync): a Done row counts only if Notion's created time is on or after the Blueprint's `v0` date in `Changelog.md` | |
| 2 | Save today's snapshot as a `tactical` source (via `blueprint-intake`) | `sources/`, roadmap |
| 3 | For each row newly Done: open the channel its wording points to (see Rules), or ask when it points to none; save evidence found as a source | `sources/` |
| 4 | Propose Timeline outcomes (and closed Customer Commitments where the task was the customer's), cited to the evidence or the snapshot line; no evidence: ask you | `Proposals.md` |

**Never:** sets `Urgency` or `Importance`; creates a `Deal` or `Category/Deal` option; deletes or archives a row (the connector can't); puts one deal's context on another deal's card.

**Ends with:** the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md`.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| Notion down | Push: approved tasks stay in `Proposals.md`, Tactical tasks group, with "approved, not pushed" at the start of the Fields cell; the next push takes them first and then removes them from the file. Sync: skipped, mark unchanged |
| No `Deal` option for this deal | Stop and ask you to add it in Notion |
| Evidence channel down | The outcome is proposed as unverified |
