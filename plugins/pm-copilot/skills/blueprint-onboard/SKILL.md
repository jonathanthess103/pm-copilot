---
name: blueprint-onboard
description: Bring a deal that is already months in onto a Blueprint - run Create, label every file in the deal folder for approval, pull the full history (folder transcripts, Gong, win channel, Gmail, internal calls, SFDC) back to the beginning with subagents, run one interview at the end, and present one combined review. Use when the user says "onboard <deal>" or "set up a blueprint for <deal> with its history".
---

# Blueprint Onboard

**Trigger:** "onboard <deal>", "set up a blueprint for <deal> with its history".

**Inputs:** account (and opp, if more than one is open); optionally **history through <date>**, inclusive to the end of that day, Pacific time.

**Rules specific to onboarding**
- File labels: **source** (becomes a source file), **output** (something built from deal content, like a one-pager), **original** (customer documents; stay where they are), **skip** (lock files, duplicates, and, when a "history through" date is given, files dated after it; the label list says why, and a later Update can bring them in).
- Default labels: `.xlsx` and `.gsheet` files, and your own work product (RFP submissions and similar), are **output**. You change one to source at Approval 1 when it is an input. A PDF is labelled from its content like any other file.
- Asking to onboard is approval to pull the full history back to the beginning, or through the "history through" date if one is given. Pulled ranges are listed in the summary, not queued one by one. With a date, anything dated after it is left out of every source type, and every source mark ends at that date, so nothing after it counts as processed.
- A `.docx` transcript and a Gong call are the same call when date and attendees match; the `.docx` wins.
- Sources are processed oldest to newest, so a later statement replaces an earlier one.
- A commitment from an old call becomes a Tactical draft only if nothing in the history shows it done and no Tactical row for the deal already covers it.
- Create's starting facts join the combined review rather than getting their own approval.
- With a "history through" date, Create's SFDC snapshot uses the same limit (Intake's SFDC row says how).

**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Run `blueprint-create` through its identifiers approval and folder setup (its starting facts wait for step 7) | Folder, ledger |
| 2 | Inventory the deal folder, subfolders included. Propose a label, type and ISO date per file; ask for any date that can't be read | Nothing |
| 3 | **Approval 1:** the label list (file, proposed label, type, date); you reply "all good" or fix by number | |
| 4 | Pull everything with `blueprint-intake` (agents under `${CLAUDE_PLUGIN_ROOT}/references/agents.md`), back to the beginning (or through the "history through" date, passed to Intake as its upper limit): approved folder sources, Gong calls with no matching `.docx` (Snowflake), win channel, Gmail, internal calls, SFDC snapshot, research | `sources/`, roadmap |
| 5 | For each source, oldest to newest, pull facts in sections mode, per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the fact-pull agent" (open it at this step). The main session then consolidates them into one proposed state | Nothing |
| 6 | **Interview:** six questions about the deal as a whole, plus internal-call owner confirmations. Answers saved as a `chat` source | `sources/` |
| 7 | **Approval 2:** one combined numbered list in the decision 14 format (no sources on it: the folder files were approved in step 3 and each pull by your yes to its cost message) | `Proposals.md` |
| 8 | Save the approval back-and-forth, apply, version, ledger, Tactical hand-off, exactly as Update steps 8 to 11 | Blueprint, Judgment, Changelog, ledger |
| 9 | Summary: files labelled, sources pulled by type and date range, sections filled, `GAP:` count, then the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md` | |

**Never writes:** anything in the deal folder outside `BLUEPRINT/`; originals are never moved or edited.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| A connector is down | Onboard the rest; the missing type's history waits for the next update, and the summary says so |
| `.gdoc`, `.gslides` or `.gsheet` with no Drive connector | List it as not read |
| A PDF over 10 pages with no `pdftoppm` | List it as not read, and say poppler is missing |
| Very large history | Agents follow `${CLAUDE_PLUGIN_ROOT}/references/agents.md`: cost stated, read-only only, and where none fits I stop and ask you. The review list may be long, and "all except N" works |
