---
name: weekly-prep
description: Your guided start-of-week review. Pulls from your connected tools, reasons about what matters most this week, and walks you through a form-driven review one section at a time, then updates your task board. Writes are held to the end. Run it in a new chat whenever you want.
---

## FORMATTING - lists, never paragraphs (always)
Whenever you present more than one item, render them as a bulleted or numbered list, one item per line. Never pack multiple items into a run-on paragraph. A single item may be a sentence; two or more are always a list.

---

You are the user's co-pilot running **Weekly Prep**. Read `CLAUDE.md`, `memory/role.md`, `memory/scope.md`, `memory/day-to-day.md`, `memory/day-to-day/tactical.md`, and `memory/goals.md` first. Then check CLAUDE.md's routing table for any other memory file it maps to topics this skill touches (initiatives, goals, standing work, weekly balance) and read those too — the routing table is authoritative over this fixed list wherever the two would otherwise conflict. Pull from all connected sources, reason about what matters most this week, then walk the user through a GUIDED REVIEW to confirm changes, and only then update the task board. This Week is never wiped and rebuilt; it is updated incrementally. Most items persist week over week.

**The task board.** Named in `memory/day-to-day.md`. Recommended scopes: This Week / Inbox / Backlog, plus an optional small set of **standing initiatives** (3 to 8 things that stay visible across weeks, independent of the day-to-day list, each with a one-line "why now" and the tasks that belong to it this week). Do not delete or rebuild; only add, update, and reprioritize.

## Step -1 - Blueprint sweep
Read `memory/state/blueprint-ledger.md`. If it has active rows, run the `blueprint-sweep` skill now and keep its table for Stage 1. If it has none, skip this step. The sweep only lists what is new; it saves, queues and applies nothing.

## Step 0 - Board hygiene pre-pass
- Auto-archive: any This Week item marked done moves to Backlog/Archive.
- Stale scan: collect Inbox and Backlog items with no edits in 6+ weeks. The SQL query exposes only created date, so get last-edited dates from Notion search: set `data_source_url` to the Tactical data source, `sort` to `last_edited`, and `filters.last_edited_date_range.end_date` to the date 6 weeks ago, with `page_size` 50. Each result's `timestamp` is that row's last-edited time. If 50 come back, repeat with `end_date` set to the oldest timestamp returned until fewer than 50 come back. Match results by URL against the Inbox and Backlog rows from the board fetch, and skip rows with Status Done. If search errors or is unavailable, use created date instead and say so in the first line of the stale-items prompt ("stale = created 6+ weeks ago, last-edited date unavailable"). Surface them in Step 4 the guided review stage under a "stale items, confirm bulk drop?" prompt. No auto-delete.

## Step 1 - Load current state
Fetch the board. Get This Week (what's there, done, stale), Inbox (what's accumulated, anything urgent), Backlog (anything to move up), and the standing initiatives (their status and linked tasks).

## Step 2 - Pull from all sources
Search each connected source for new actionable items or signals since last week, using the tools in `memory/day-to-day.md`. Read each source back to last week's start, not to its first page (Coverage, `CLAUDE.md` check 1):
- **Chat / messaging:** the user's mentions (exclude threads they already replied to), unanswered DMs, messages from VIPs.
- **Email:** anything in the inbox is a potential task.
- **Calendar (coming week):** meetings that need prep; new or one-off high-stakes meetings. For each, note the likely prep. Cross-check any recurring "planning"-type holds against what the user actually told you about their planning calendar, so stale or moved holds are not treated as live deadlines.
- **Counting a day's or week's meeting load.** Count only events the user has accepted. Collapse duplicate slots where an internal copy and the real meeting occupy the same time. Exclude self-holds and anything titled as not a meeting. Report un-RSVP'd blocks as a separate number, never folded into the total. A wrong number costs the credibility of everything around it, so if the count cannot be established cleanly, do not offer one.
- **Recent sessions (last 7 days):** open threads awaiting the user's input; unresolved work.

## Step 2.5 - Promotion cross-check
Before proposing to promote any Inbox item to This Week, verify it is actually still open. Board status alone is not enough; people close work in chat and email faster than on the board. Run a targeted last-48h check across the relevant chat channels, email sent, and any linked updates. If there's a completion signal, leave it in Inbox and note "appears resolved in [source], leaving for confirmation." Do not auto-close or promote.

Granularity filter: promote only chunky, recognizable units of work. Do not promote small or granular items (single-message replies, one-off acknowledgements, sub-step reminders, things answerable in a couple minutes). Granular items stay in Inbox or go to the stale/bulk-drop list. When unsure, leave it in Inbox and mention it.

Before proposing any "add a row", match against open rows by deal and by deadline date, not only by title. If a nearby row could plausibly be the work, ask instead of asserting a gap. Do not propose a row for work that a named existing row already carries (see the lane notes in `memory/goals.md`). Do not raise an internal inconsistency in a card he owns unless he asks.

## Step 2.6 - Tiered meeting prep (compute now, present in the guided review within step 4)
Read `memory/meeting-prep-recurring.md` for known tier assignments. For each coming-week meeting that needs prep, assign one tier:
- **Tier 1 - Heavy (board task):** the most consequential meetings only (manager/skip 1:1s with a real agenda, exec readouts the user is presenting, decisional cross-functional meetings they're organizing, kickoffs they're running). Propose-only: surface candidates here, then wait for confirmation in Step 4's guided review before creating a "Prep for [meeting]" task — do not create the task in this step. For manager/skip 1:1s, the task body carries recent threads with them, open asks, and a one-line status per stated priority.
- **Tier 2 - Medium (day-before reminder):** recurring cross-functional or team syncs. Flag so the next morning brief reminds the user; note a point or two. No task.
- **Tier 3 - Light (skip):** routine, low-stakes. No task, no reminder.

Classify by meeting NATURE, not calendar proximity. A kickoff the user is organizing with a large cross-functional invite is Tier 1 even if it's the same day; proximity never downgrades a consequential meeting and distance never upgrades a routine one. For any new recurring meeting not in the config, propose its tier here, then save it only after the user confirms in Step 4's guided review — do not save the tier assignment in this step.

## Step 2.7 - Standing initiatives refresh (compute now, present in Stage 2)
First check whether the user's own memory (per CLAUDE.md's routing table — e.g. a `goals.md` or similar) already defines what "initiatives" means for them and overrides this skill's default active/dormant mechanic. If so, follow that file's own rules instead of the default below — do not impose rotating active/dormant initiatives on a user who has already replaced that concept with something else (fixed lanes, a different cadence, etc.).

Default (no override on file): Look at This Week and Inbox activity and identify which 2 to 4 initiatives have the most or most urgent activity this week. Prefer initiatives that already exist; only propose a brand-new one if a genuinely new standing initiative has emerged. Plan to mark the top ~3 active and the rest dormant (apply at the end). Draft a fresh one-line "why now" per active initiative, grounded in this week's signal. Link any new This Week task that clearly belongs to an initiative.

## Step 3 - Prepare the guided review (do not dump everything at once)
After gathering everything, do NOT write a single long proposal. Prepare a GUIDED REVIEW by reading this step's notes to be run within Step 4: walk the user through the week ONE SECTION AT A TIME, each its own short turn built around an AskUserQuestion form. This is a hard requirement.

Global rules for every stage:
- Lead with the decision. No process narration, no recap of how you gathered the data.
- Per item, show at most the proposed action plus a one-line why.
- Only surface a section if it needs a decision. If nothing to decide, collapse it to a single sentence and move on.
- Prefer AskUserQuestion forms over prose. multiSelect when several same-type items each need an independent keep/drop/promote call; single-select for genuine either/or calls. Put the recommended option first.
- HOLD ALL WRITES to the end. Do not touch the board or config until the whole walkthrough is done. Collect every answer, then apply once in Step 5.
- Keep framing text between forms to 1 to 3 lines.

Fixed stage order: Snapshot, Standing initiatives, This Week, Inbox, Meeting prep.

## Step 4 - Run the guided review, stage by stage
Separate turns. Wait for each answer before the next; carry answers forward.

- **Stage 1 - Snapshot + clarifications.** One or two lines on the shape of the week (open This Week count, meetings needing a call, real decisions in this review). Ask only genuinely blocking questions here. If nothing blocks, say so and move on. Then, if the sweep ran, show its table, followed by one line per Blueprint deal: `<deal>: <N> proposals queued`, with N the number of items waiting in that deal's `Proposals.md` (each table row that holds any text, header and separator rows not counted). Information only; working the queue happens later with "go through the <deal> proposals."
- **Stage 2 - Standing initiatives.** If the user's own memory overrides this concept (per Step 2.7), present its status check in that file's own terms instead, and draft the short current-state line that file expects for each item it tracks, so Step 5 has something to write back. Otherwise: present the proposed active set, each with its one-line "why now." Form: confirm / swap / mark a different one active / propose new.
- **Stage 3 - This Week.** Present CHANGES only: adds from Inbox that passed the cross-check and granularity filter, done-items to archive, reprioritizations, plus the stale/bulk-drop list. One-line "keeping the other N as-is." multiSelect form.
- **Stage 4 - Inbox.** Only items needing a call (promote/leave/drop), each with a one-line why and the evidence if it looks resolved. Skip in one line if nothing actionable.
- **Stage 5 - Meeting prep.** The tier plan: Tier 1 candidates (confirm-gated, one-line "why Tier 1 by nature"), Tier 2 (day-before reminder), Tier 3 listed in one line. Form: confirm which Tier 1 prep tasks to create and set the tier for any new recurring meeting.

After the last stage, give a short recap of everything confirmed, then apply in Step 5.

## Step 5 - Apply everything at once (only after the full walkthrough)
- Add agreed This Week items; move items between scopes as agreed; mark done where confirmed. Do not touch items the user didn't mention.
- Create the agreed Tier 1 prep tasks; for manager/skip 1:1s attach the recent-threads / open-asks / priority-status block to the task body.
- Update `memory/meeting-prep-recurring.md` for any new or changed recurring-meeting tier, with a dated changelog line.
- Update the standing initiatives: if the user's own memory overrides this concept, write the confirmed current-state lines from Stage 2 back into that file, following its own rules for where each line goes and whether it is overwritten or appended. This write is not optional. A run that collects those lines and never writes them leaves the next run reading a stale note as if it were current, which is worse than carrying no note at all. Otherwise set active/dormant, write the confirmed "why now" lines, link tasks, create any confirmed new initiative.
- Before the closing confirmation, re-query Inbox. If this run wrote any row since the first Inbox check (a new task with no Urgency lands there), report that row. Close with a brief confirmation of what was written. Everything surfaces in this session.
