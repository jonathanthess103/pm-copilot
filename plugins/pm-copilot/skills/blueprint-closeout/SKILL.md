---
name: blueprint-closeout
description: Final update for a deal Blueprint when its opportunity closes - catch up unprocessed sources, take the final SFDC snapshot with lost reasons, run a short close-out interview (three questions if lost, one if won), propose the Close-out section and final changes for approval, and set the ledger status. Use when the user says "close out <deal>" or "<deal> closed won/lost". Never moves or deletes anything.
---

# Blueprint Close-out

**Triggers:** "close out <deal>", "<deal> closed won/lost".

**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Run `blueprint-update` on anything not yet processed (full catch-up) | As Update |
| 2 | Pull the final SFDC snapshot through `blueprint-intake` (its `sfdc-snapshot` row), including the lost-reason fields in the setup file's table | `sources/`, roadmap |
| 3 | Interview. Closed-lost: (1) why it really went the way it did; (2) what you'd do differently; (3) whether and when to re-engage, and on what trigger. Closed-won: "anything to record before this closes?" Answers saved as a `chat` source through `blueprint-intake` | `sources/`, roadmap |
| 4 | Propose: the Close-out section (section 16: outcome, close date, customer-stated reason with citation, who won, re-engage trigger or date; the user's own read goes to Judgment.md), Timeline entry, final Deal Snapshot values, open Customer Commitments to close as dropped (lost) or done (won), Judgment bullets from your answers. Open Tactical rows listed, not changed | `Proposals.md` |
| 5 | Apply what you approve; new version | Blueprint, Judgment, Changelog |
| 6 | Ledger status set to closed-won or closed-lost | Ledger |

**Never:** moves, renames or deletes anything in the opp folder; changes Tactical rows; edits the Router header (status lives in the ledger).

**Ends with:** the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md`.

**When something can't be reached:** SFDC down: the close-out runs without the lost-reason fields, and the record says so. You don't answer the interview: the close-out waits in `Proposals.md`; the ledger stays active until you do.
