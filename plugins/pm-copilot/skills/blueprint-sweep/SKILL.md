---
name: blueprint-sweep
description: Weekly read-only pointer for every active deal Blueprint - a table of what is new since each deal's marks in Gmail, internal-call notes, Gong calls (via Snowflake), Tactical and Salesforce. Saves, queues and proposes nothing, and does not scan Slack. Called by weekly-prep as its first step; also on "run the blueprint sweep".
---

# Blueprint Sweep

A pointer, not a pull. It shows what happened on each Blueprint deal since the last time that source was processed, so you can decide which deals to work. Processing a deal is a separate request (Intake, "process this call", "go through the <deal> proposals"), each with its own cost message and your yes.

**Trigger:** called by weekly-prep as its first step; also "run the blueprint sweep" on demand.

**Reads:** `memory/state/blueprint-ledger.md`; each active deal's `Router.md` (header identifiers and the source roadmap's marks); the deal's newest `tactical` and `sfdc-snapshot` source files; the SFDC fields table and the Gmail exclusion in `memory/day-to-day/blueprints-setup.md`.

**Rules**
- Deals with no ledger row are never touched. An empty or missing ledger means the sweep returns at once.
- Only ledger rows that are `active` with a Last updated within 60 days are swept. Every other `active` row is named in the output as not swept, with its Last updated date, so a deal that has gone quiet does not drop out of view.
- **Report only.** It never saves a source, never starts any agent, never runs a fact-pull, never drafts or queues a proposal, and never writes to the Blueprint, Judgment, Changelog, Proposals, Tactical, SFDC or the ledger. No mark moves.
- **Main session on purpose.** Sweep reads in the main session, with no agent, because it saves nothing. Its Snowflake reads are `SELECT` statements only, one statement per call. The `agents.md` rule against bulk pulls does not apply: nothing is pulled into source files.
- **One read per deal per source**, each from that deal's own mark. No batching across deals.
- **A table of what happened, no verdicts.** It does not flag, rank or label anything as an issue, and applies no thresholds or staleness rule.
- **Slack is never read.** The disclaimer under Output is printed once per run.
- **Marks:** the latest Date and time among the roadmap rows of that type (by time, not by place in the table). A type with no row has no mark: the cell says "no mark" and nothing is listed for it, since a full history is not a weekly pointer. Marks are never invented. A mark with no time (a date-only roadmap row) is read as `00:00:00` on that date for Gong, as `agents.md` does for Gong; for the internal-call list it is shown as "no usable mark", since the Notion agent rule treats a date-only mark as unusable.

**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Read the ledger and pick deals (rules above). None to sweep: say so, print the not-swept line (Output) if any `active` row was skipped, and stop | Nothing |
| 2 | Per deal, read the router header and the marks | Nothing |
| 3 | Gmail. Search the router's customer domains and Gmail deal label from the mark's own date, inclusive (Gmail's date filter takes dates only), and append the exclusion from the Gmail section of `memory/day-to-day/blueprints-setup.md` (none if it says none), so a reply on the mark's day is not missed. Threads already saved that day show again; that is accepted. List subject and message count per thread. Gmail search returns no dates, so none is shown | Nothing |
| 4 | Internal calls. Query the meeting-notes database for notes created after the `internal-call` mark whose title holds the account folder name from the router header. List title, created time (Pacific) and count. More than 50 matches: say so and show the first 50 | Nothing |
| 5 | Gong calls. One `SELECT` for the deal's opportunity ids (the router's SFDC opportunity ID plus every id on its "Prior opp on this account" line), using the list statement in `~/.claude/agents/blueprint-fetch-snowflake.md` unchanged except that `Since` is the `external-call` mark and no Upper limit is set. List title, start time (Pacific) and participants. Never select transcript text. A call with no transcript length is listed and marked "no transcript yet" | Nothing |
| 6 | Tactical. Read the deal's rows by the router's `Deal` value and compare statuses with the newest `tactical` snapshot. Count rows changed, added or Done. No snapshot: "no snapshot" | Nothing |
| 7 | SFDC. Read the fields in the SFDC fields table for the deal's opportunity ID and compare with the newest `sfdc-snapshot` source. Count fields changed. No snapshot: "no snapshot" | Nothing |
| 8 | Print the output below and the closing line | |

**Output**

One summary table, then the items under it per deal.

| Deal | Gmail threads | Internal calls | Gong calls | Tactical rows changed | SFDC fields changed |
|---|---|---|---|---|---|
| `<deal>` | `<n>` | `<n>` | `<n>` | `<n>` | `<n>` |

Under the table, for each deal with anything new: the Gmail threads (subject, message count), the internal notes (title, time), the Gong calls (title, start, participants), and the Tactical and SFDC changes by name. A cell that could not be read says "not reached", never 0.

Then, when any `active` row was skipped by the 60-day rule, one line: `Not swept (last updated more than 60 days ago): <deal> (<Last updated>), <deal> (<Last updated>)`. Working a deal again (for example "update this") sets its Last updated and brings it back into the sweep.

Then, once, after every deal:

> Slack not scanned. This is deliberate: Sweep is a pointer, not a full scan. Think back on which of these deals have had an active win channel since you last refreshed their Blueprint, and update the ones you want to (ask me to pull the <deal> win channel).

Weekly-prep adds its own line per deal, `<deal>: <N> proposals queued`, counting the items waiting in `Proposals.md` as `blueprint-read` does. Sweep does not.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| Laptop asleep at 7:00 | Runs when weekly-prep runs; a late start is fine (decision 7) |
| A connector is down or a read fails | That cell says "not reached" for that deal; the other cells and deals continue |
| A router or marks can't be read | That deal is named as skipped and the others continue |
| Gong's nightly load (about 01:30) has not caught up | A late-loading call can be missed; accepted (O10) |

**Ends with:** one line per deal in the form of `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md`: `Read: [files]. Saved: none. Not read: [files].`, then the workspace line `Opened: [systems]. Not opened: Slack.`
