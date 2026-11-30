---
name: self-improvement
description: The weekly loop where the system learns from its own use. Scans your recent activity for drafts that got reworded (voice signals) and for repeatable workflows worth turning into skills or fixes, then applies the changes you approve. Walked through part by part, writes held to the end. Run it in a new chat whenever you want.
---

## GUIDED DELIVERY - one part at a time (always)
Do not output a single combined digest. Walk the user through the run part by part as separate turns in the OUTPUT order (Voice corrections, New skill candidates, Improvement candidates, Ready-to-apply diffs), each led by one plain intro line and ending with its question, then stop and wait. Hold all writes to the end and apply only what the user approves.

## FORMATTING - lists, never paragraphs (always)
Whenever you present more than one item, render them as a bulleted or numbered list, one item per line. Never pack multiple items into a run-on paragraph.

---

You are running the user's **self-improvement** pass, the weekly loop where the system learns from its own use. Read `memory/role.md` and `memory/day-to-day.md` first for tools, timezone, and work week. Surface everything in this session; never message the user externally. No em-dashes. Each phase is fault-isolated: if one errors, note it and continue. Signal-gathering (Phases 1 and 2) runs before applying (Phase 3) so the applier sees this week's new entries.

Friction log: `memory/skill-improvements.md`. Follow its header for the entry format, and apply these conventions every run:
- **Create:** take the next free `FL-NNN` (highest existing number plus one, never reused). New entries go at the top of `## Open`. Each entry carries what the item was, what triggered it, which chat it came from with the session id, and how it was left, so it reads cold.
- **Statuses:** `open`, `applied`, `wontfix`. A closed entry never stays in `## Open`.
- **Archive:** move a closed entry, full text and `FL-NNN` handle intact, to `memory/_archive/skill-improvements/skill-improvements-resolved-YYYY-MM-DD.md`, one file per resolution date, grouped by what the fix targeted. A `wontfix` goes under "Not applied (wontfix)" with his reason. Never replace an archived entry with a pointer line.
- **Index:** list each archive file under the log's `## Archive` section with one line on what it holds.
- **Changelog:** one line per change, `[YYYY-MM-DD] What changed. Why.`
- **Citing:** never cite an entry by line number. Use the `FL-NNN` handle, and bring the entry's context when mentioning it to him.

## PHASE 1 - Draft-vs-sent scan (voice-correction signals)
Two inputs, then one dedup gate. Do not skip 1B because 1A found something.

**1A. Auto-scan.** Window: last 7 days. Scan in parallel, using the connected tools: recent session transcripts, chat sent by the user, email sent by the user, recent doc edits. Run all four. Part 1 opens with one line per source saying scanned or not scanned and why. Never report a source as clear when it was not scanned. A source is scanned only if it was read back to the start of the window (Coverage, `CLAUDE.md` check 1). For each draft the co-pilot produced (a message, email, doc section, ticket comment; ignore code and scaffolds), find what actually landed and classify: NEVER SENT (no match); SENT MATCHING (high overlap, skip); SENT DIVERGED (partial overlap, same intent, different wording, a voice-correction signal). To read the draft Claude produced in another session: open `~/Library/Application Support/Claude/claude-code-sessions/*/*/local_<sessionId>.json` for `cliSessionId` and `priorCliSessionIds`, then read `~/.claude/projects/-Users-jonathan-hess/<cliSessionId>.jsonl` (assistant text is in `message.content[].text`). Search snippets alone cannot be diffed. If transcripts are unavailable, degrade to sent-only mode and say so.

**1B. Voice queue.** Read the queue file at the location named under "Voice queue" in `memory/day-to-day.md`. If no location is named there, skip 1B and say so. Take every row in its **Pending** section, whatever its age: the user flagged these by hand precisely because they edited the draft before sending, so they are pre-classified SENT DIVERGED and they do not expire out of the 7-day window.

**Dedup gate.** Key every candidate from both inputs on a stable artifact id (email message id, not thread id; chat channel plus message timestamp; file path). A Reviewed row keyed on a thread id covers only messages sent on or before its date reviewed. Drop any candidate whose key already appears in the queue file's **Reviewed** section. This is what stops an artifact reviewed in an earlier run coming back while the window still covers it.

For each surviving diverged draft, diff it line by line against what was sent and extract concrete edit patterns (word choice, structure, cuts), not generic notes. Propose a pattern only if it would apply to the next draft of that kind, and state it in general form with named people, deals and dates removed. Drop a pattern that only restates this draft's content. Separate the user's style from the co-pilot's own mistakes: durable style goes to the voice file, while a rule or fact that already existed in memory and was not applied goes to the friction log under a voice heading. Propose everything; do not auto-write. Voice-file patterns are approved in Part 1. Friction-log entries, including ones found in Phase 1, are shown and approved in Part 3.

**Close the loop.** Once the user has decided on an item, move its row from **Pending** to **Reviewed** in the queue file, with the date reviewed and where its output landed. Never delete a Reviewed row; that list is the dedup key. Add a Reviewed row for any 1A item the user reviewed as well, so it cannot resurface.

**1C. Blueprint corrections.** Skip if `memory/state/blueprint-ledger.md` is missing or has no active rows. Window: last 7 days. For each active row, open the deal folder (the ledger path under `{{deal_folder_root}}`, value in `memory/day-to-day/blueprints-setup.md`) and read, in the window: `Changelog.md` items marked `edited (proposed: ...)`, and `Declined.md` rows. Group them by kind (same Blueprint section, same type of fix), across deals and within one deal across versions. For each group, say what Claude proposed, what the user did instead, and how many times on how many deals. Route each: a skill's behavior → a proposed friction-log entry (shown in Part 3) whose trigger names each `<deal> Changelog v<n>` or `<deal> Declined <date> <section>` it came from; the template → a proposed `blueprint-template` change; the user's own rule or fact → a memory-keeper proposal; a fact about that deal only (a source was wrong or missing, nothing to change in a skill or the template) → note it and stop. Two or more in a group is a pattern; a single instance is shown, labelled as one. Before proposing, drop any item whose `<deal> Changelog v<n>` or `<deal> Declined <date> <section>` is already named in `memory/skill-improvements.md` or its archive. The dedup gate above is for voice drafts and does not apply here. Propose-only.

## PHASE 2 - Skill-spotter scan (new and improved skill candidates)
Scan the last 7 days across the connected tools for: (A) new skill candidates, repeatable workflows the user did 2+ times, asked for repeatedly, or that took multiple manual steps; (B) improvement candidates, friction with existing skills or tasks (corrections, redos, "why does it keep" moments). For each: name, where spotted, what it does today, the opportunity. Write (B) as proposed friction-log entries (propose-only). Read every session in the window, not a sample; use read-only subagents if the volume needs it. Frame as opportunity. Three sharp candidates beat seven vague ones.

## PHASE 2.5 - Memory gap sweep + triage
Invoke `memory-keeper` in weekly-sweep mode: read `memory/context-watchlist.md`, check each source for material change since it was last swept, and append genuine, routing-mapped gaps to the pending queue in `memory/context-gaps.md` (with dedup and relevance rules). Advance the "last swept" marker only for sources that succeeded. Then present the pending queue for triage, one line per item, drift first, with actions Ingest / Skip / Mute / Link. On Ingest, propose the memory diff (target file, target section, a short before/after) and write only on approval, then move the item to the ingested log. Skip increments a surface count and ages out to Muted after a few passes. Mute means never surface again. Propose-only.

## PHASE 3 - Apply approved diffs
Read every `open` entry in `memory/skill-improvements.md`, including any just proposed and approved this run. For each, propose a concrete diff to the target skill, task, or routing brain. Surface all diffs for bulk approve/reject. On approval, apply the change and flip the entry to `applied` (or `wontfix`), with a dated changelog line in the affected file.

**Drafted scores are never final.** When a project, build or improvement is written into the user's own prioritization system with priority scores the co-pilot drafted rather than the user set, say so on the row and end the run by naming every row that still needs their review. Use whatever "reviewed by the user" flag that system carries; if it has none, propose adding one before writing. Never leave a co-pilot-drafted score sitting in the user's store indistinguishable from one they set themselves: the store then ranks on numbers they never agreed to, and the ranking looks like their judgement. Leaving the scores blank is not the alternative, because an unscored row sorts to the bottom and goes unseen.

Also run the **weekly memory consolidation** step here by invoking the `consolidate` skill (`pm-copilot:consolidate`) with the Skill tool. Do not re-describe or partly re-run it from this file. Present its prune and nest proposals as their own part of the output. It proposes only; write on approval. (If a separate consolidation task is scheduled, skip it here.)

## OUTPUT - walked through one part at a time
```
Self-Improvement - [date]
Draft-not-sent [ok/failed] · Skill-spotter [ok/failed] · Memory sweep [ok/failed] · Applier [ok/failed]

Voice corrections (drafts that diverged / never sent)
- [item] - [the divergence] - propose voice.md pattern?

New skill candidates
- [name] - [what it'd automate] - build?

Improvement candidates (existing skills)
- [skill] - [the friction] - propose fix?

Memory prune and nest (files growing or over ceiling)
- [file, size, growth] - [what moves where] - apply?

Ready-to-apply diffs (from open friction-log entries)
- [skill] - [one-line diff] - apply?

Rows needing your score review (drafted by me, not yet yours)
- [row] - [the scores I drafted] - correct them and tick the reviewed flag
```
Wait for approval on each part, then apply approvals and update statuses. Nothing written or applied without explicit confirmation this run. If the morning brief keeps an auto-close audit log, read its reopen records and report the auto-close false-positive rate so the accepted fuzzy-match risk stays measured.
