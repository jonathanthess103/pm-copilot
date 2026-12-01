---
name: blueprint-intake
description: Bring raw material into a deal Blueprint's sources/ folder - a pasted or Gong call transcript, an internal call, an email thread, a win-channel or DM range, an SFDC snapshot, a deal-folder document, research, or something the user says in chat - converted to the source-file format, named, de-duplicated, and added to the router's roadmap. Use when the user says "process this call", "add this to <deal>", "pull the <deal> emails", "pull the <deal> win channel", or pastes or tells something about a deal, and when Create, Update or Onboard need sources. Never edits the Blueprint itself.
---

# Blueprint Intake

**Triggers**
- Called by Create, Update and Onboard
- Your words: "process this call", "add this to <deal>", "pull the <deal> emails", "pull the <deal> win channel", or pasting or telling me something about a deal

**Inputs:** deal; what to bring in (a named item, a pasted text, a source type and date range, or "everything since the marks"); optionally an **upper limit date** (inclusive to the end of that day, Pacific time), passed by Onboard.

**Where each type comes from**

| Type | Pulled from | Rule |
|---|---|---|
| `external-call` | In order: `.docx` transcript in the deal folder; a transcript you paste from Gong; Gong via Snowflake by opp ID, through `blueprint-fetch-snowflake` per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the Snowflake fetch agent" | `.docx` wins (decision 18). Asked to process a call with nothing pasted: ask you to paste it, offer Snowflake as the next-day, higher-token option. Onboard backfill uses the same section: it lists the calls, drops every call that matches a `.docx` by date and attendees, and fetches transcripts only for the calls left |
| `internal-call` | Your meeting-notes database (setup file), newer than the newest `internal-call` row in the router roadmap, through `blueprint-fetch-notion` per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the Notion fetch agent"; or a transcript you paste | Speaker labels: no, unless the pasted text has them. External vs internal: classification rule above |
| `phone-call`, `text` | You, in chat | Saved verbatim |
| `email` | Gmail: customer domain(s) plus your deal label (router header), newer than the mark (the newest `email` row in the router roadmap): search from the mark's own date, and pass the mark's Date and time to the fetch agent as Since (a mark with no time: `23:59` on that date), per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the Gmail fetch agent" | One file per thread; layout per `${CLAUDE_PLUGIN_ROOT}/templates/blueprint/source.md` (one `### [YYYY-MM-DD HH:MM] Sender` line per message, one paragraph per line below it). With an upper limit, a thread's file holds only the messages through that date; later messages arrive in a new file when they are pulled (source files are write-once) |
| `win-channel` | Slack, newer than the newest `win-channel` row in the router roadmap, through `blueprint-fetch-slack` per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the Slack fetch agent" | One file per date range, and a second file for replies to threads that started before the mark, when there are any (as with an email thread's later messages, they arrive in a new file) |
| `dm` | Not fetched by intake. The morning-brief DM scan proposes a DM-range file (decision 16), or you tell or paste it | One file per date range |
| `tactical` | Not fetched by intake. `blueprint-tactical` reads the deal's Tactical rows and hands them over | Write-once snapshot, one file per sync, named `YYYY-MM-DD_tactical_<short-name>.md`: one line per row, `[YYYY-MM-DD HH:MM] <task name>: <status>` (Pacific). The roadmap row's Date and time is the sync time, `YYYY-MM-DD HH:MM`. Finding newly Done rows against the previous snapshot is `blueprint-tactical`'s job, not intake's |
| `sfdc-snapshot` | Snowflake; fields from the SFDC fields table in `memory/day-to-day/blueprints-setup.md`, and none outside it | Dated snapshot, each value written with its field name. With an upper limit, values as of that date from field history where it exists; otherwise current values, labelled "as of pull date" |
| `doc` | Files in the deal folder that you name, or that Onboard labelled source; `.gdoc`, `.gslides` and `.gsheet` through the Drive connector; a PDF with the Read tool (more than 10 pages needs `pdftoppm`, from poppler) | Original stays where it is (3a) |
| `research` | Research tools | Firmographics and outside research |
| `chat` | What you say in any session | Verbatim, session id in the header |

**How a call gets classified**

| Evidence | Call type |
|---|---|
| Any attendee at the customer's email domain (router header), from the calendar invite or the transcript's participant list | `external-call` |
| Every attendee at your company's domain (setup file) | `internal-call` |
| No invite, no domains (e.g. a pasted transcript with first names only) | Speaker names checked against People in the Blueprint. If still unclear, I ask you once |
| A call or note an agent listed (Notion attendees, Gong participant tags) | A Gong `non_company` participant: `external-call`. Where the list shows no customer-side participant, I flag it to you and ask; it is not `internal-call` until you confirm, whatever the row above says |


**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Read the router for identifiers and marks (via `blueprint-read`) | Nothing |
| 2 | Fetch; skip anything already in the roadmap (match the `Origin` row in each saved source file's header) and anything dated after the upper limit | Nothing |
| 3 | Classify calls (rule above). Convert to the source-file format; ISO-date name `YYYY-MM-DD_<type>_<short-name>.md`; an agent only under `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, "Rules for any agent" | Nothing yet |
| 4 | Save every source this run brought in. Each reached this step because you asked for it: you named, pasted or told it, asked for a pull ("update this", "pull the <deal> emails", Onboard, Create), or said yes to a fetch agent's list and cost message (that yes approves the files; anything you dropped from the list was not fetched). Move each file a fetch agent staged from `sources/_staged/` into `sources/` and add its roadmap row in this same session, while the agent's return is in hand: a roadmap row for a file the Gmail, Slack, Notion or Snowflake agent saved takes its Date and time from that agent's return, not from the file's date, as that agent's section in `${CLAUDE_PLUGIN_ROOT}/references/agents.md` says. A pull that `agents.md` says adds no roadmap rows (a Gmail pull with a failed thread, a Slack pull that did not finish) leaves its files in `_staged`, and the report says so | `sources/`, `Router.md` roadmap |
| 5 | Hand back the list of new source files to the caller | |

**Never writes:** `Blueprint.md`, `Judgment.md`, `Changelog.md`, Tactical, SFDC. Never edits an existing source file.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| A connector is down | Skip that type, say so, and keep the others; its mark doesn't move |
| External call, nothing pasted | Ask you to paste it from Gong; Snowflake if you say it can wait |
| Can't tell external from internal | Ask you once |
| `.gdoc`, `.gslides` or `.gsheet` with no Drive connector | List it as not read |
| A PDF over 10 pages with no `pdftoppm` | List it as not read, and say poppler is missing |
| A file with no readable date | Ask you for the date |

**Ends with:** `Saved: [files]. Left in _staged: [files]. Not reached: [types].`
