---
name: blueprint-update
description: Update one deal Blueprint from new material - a call, email, win-channel range, or anything the user tells - via the post-call interview (calls only; every other source goes straight to proposals), one numbered approval list, then a new version logged in the Changelog. Also runs "update this" (template migrations, then everything new since the marks) and works the queued Proposals.md items. Use when the user says "update the <deal> blueprint", "process this call/email for <deal>", "update this", or "go through the <deal> proposals". Never writes without approval.
---

# Blueprint Update

**Triggers:** "update the <deal> blueprint", "process this call/email/thread for <deal>", "update this" (on a Blueprint), "go through the <deal> proposals".

**Inputs:** deal; what's new (a source you name or paste, or "everything since the marks"); or "go through the proposals" to work only the queue (steps 1 and 7 to 12 run on the items already in `Proposals.md`; steps 2 to 6 do not run); or "queue only" (called by memory-keeper for a `chat` source already saved by Intake): run steps 1, 4 and 6, then stop and report how many items were queued.

**Steps**

Steps 1 to 12 run in the main session, which has the user's rules loaded. Only step 4 uses subagents, and only to pull facts, always through the `pm-copilot:blueprint-fact-pull` agent.

| # | Step | Writes |
|---|---|---|
| 1 | Read the Blueprint (`blueprint-read`, current) | Nothing |
| 2 | "Update this" only: apply `${CLAUDE_PLUGIN_ROOT}/templates/blueprint/template-changelog.md` migrations newer than this Blueprint's template version. This is how a Blueprint skipped by `blueprint-template`'s apply-to-all pass (closed, or quiet for 60 days) catches up | Blueprint (content and header template version), ledger (template version) |
| 3 | Bring in the new material (`blueprint-intake`) | `sources/`, roadmap |
| 4 | For each new source, pull facts in sections mode, per `${CLAUDE_PLUGIN_ROOT}/references/agents.md`, section "Calling the fact-pull agent" (open it at this step). A `chat` source (the user's own words) is read in the main session instead, with no agent and no cost message | Nothing |
| 5 | **Interview, calls only.** Runs only when step 3 brought in a call (`external-call`, `internal-call` or `phone-call`): live conversation leaves room for interpretation, so the user's read is asked for. Every other source (email, win-channel, `dm`, `text`, `chat`, `doc`, `research`, `sfdc-snapshot`) skips this step and goes straight to step 6, and so does "go through the proposals". When it runs: six questions in one message: (1) overall tone, and why; (2) what surprised you, or was notably absent; (3) anything name-dropped (competitors, partners, tools, people), or any competitor you suspect they're also looking at; (4) which prior commitments are already done, listing every open one by owner, item and due date; (5) anything off the record, or missed by the transcript; (6) anything that changes what matters most, what to take at face value, or the private / game-theory read; internal calls add "confirm who owns each action item." Wait | Nothing |
| 6 | Build proposals. First read `Declined.md`. A proposal matching a declined item comes back, marked "you turned this down on <date>", only when a source added after the decline brings information the declined version didn't have (a new fact, date, person or detail). A source that only restates it gets one unnumbered line below the list, needing no answer: "<who> restated <item>; still declined". Apply the silent rules (3c: later statement beats earlier; Gong/invite/email name beats Notion AI; an internal opinion isn't a customer fact); compare against the Blueprint and Judgment; mark material conflicts `CONFLICT:`. **Judgment proposals (decision 11):** distill what the user said into a proposed bullet for the right section; it is written only as approved or edited. When step 5 ran, until step 8 saves the session, a proposal from the user's words cites "your interview answer <n>". Facts from the user rather than the customer are labelled `(his read)`. Buying and Paper Process gets proposals from every source, inferred ones labelled. Commitments: the user's become Tactical task drafts (explicit plus suggested; internal, external, admin), the customer's become Customer Commitments. Anything the user says is already done is not proposed anywhere. A changed price or term becomes a Tactical task to make that SFDC change. | `Proposals.md` |
| 7 | **Approval:** show the numbered list (CONFLICT, Judgment, Blueprint by section, Customer Commitments, Tactical tasks), then any "still declined" lines. Read the user's reply as written. CONFLICT and Judgment items need an explicit answer; a blanket "the rest is fine" does not cover them. Any answer that leaves the current value in place instead of the proposed change is a decline, whatever the wording. If the reply leaves items unanswered, ask once: "<N> items left: approve, decline, or leave queued?" Nothing is applied or saved until that answer | |
| 8 | After the user's last reply on the list (including the answer to step 7's question, if it was asked), save the session's full back-and-forth once as one `chat` source via `blueprint-intake`, named `<date>_chat_<source short-name>-analysis.md`, next to the source it analyses. Word for word on both sides: each Claude message is copied exactly as one block under a `Claude:` line, tables included; each line from the user is one `<user's first name>:` line; a quote the user replies to goes on its own `<user's first name> (quoting):` line, so a cited line holds only the user's words. Blueprint and Judgment cite only the user's lines in it, never Claude's | `sources/`, roadmap |
| 9 | If step 5 ran, replace each "your interview answer <n>" cite with the user's line in the step 8 file. Run `blueprint-voice` (`blueprint-entry`, with section and target file) on every row going into `Blueprint.md` or `Judgment.md`; a row it stops on is shown to the user before anything is written. Apply approved items using each section's write mode; an item the user edited is logged with `edited (proposed: <original value>)` in the Changelog's New value; replaced values to the Changelog. Items the user declined go to `Declined.md` with their source; log a decline only where the user declined. Unanswered items stay queued | Blueprint, Judgment, Changelog, Declined, Proposals |
| 10 | New version if anything was applied or declined: Blueprint header, Changelog entry, ledger version. Ledger "Last updated" is set to today whenever the user worked the deal in this session, version or not; `blueprint-sweep` never sets it | Blueprint, Changelog, ledger |
| 11 | Hand approved tasks (including SFDC-change tasks) to `blueprint-tactical`; never write to Tactical here | |
| 12 | End with a summary of what this session changed (by section, old to new; declined; still queued), then the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md` | |

**Never writes:** anything without the user's approval; `Judgment.md` content the user didn't approve; SFDC (changes become Tactical tasks); Tactical directly.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| A source can't be pulled | Continue with what came in; say which, so you can paste it |
| You don't answer the interview (calls) | Wait; nothing is proposed from guesses about your read |
| Session ends before you answer the list | Nothing is applied or saved. Everything stays in `Proposals.md` for next time; until then the back-and-forth exists only in the session log |
