---
name: blueprint-create
description: Set up a new deal Blueprint for one opportunity - look up and confirm the deal's identifiers, create the BLUEPRINT/<opp>/ folder from the master templates, add a ledger row, and propose the starting facts (SFDC snapshot, prior closed-lost opps, firmographic research) for approval. Use when the user says "create a blueprint for <account>" or "set up a blueprint for <deal>", or when Onboard existing deal calls it. Does not pull call, email or win-channel history.
---

# Blueprint Create

**Trigger:** "create a blueprint for <account>", "set up a blueprint for <deal>". Also called by Onboard existing deal.

**Inputs:** account name (required); opp, if the account has more than one open opp.

**Steps**

| # | Step | Reads | Writes |
|---|---|---|---|
| 1 | If `memory/day-to-day/blueprints-setup.md` does not exist, copy `${CLAUDE_PLUGIN_ROOT}/templates/blueprint/blueprints-setup.md` there, tell the user to fill in the blanks its first paragraph lists, and stop. Otherwise check the ledger for this account: an active opp means offer "update this" and stop; only closed opps means hand to `blueprint-newopp` (unless `blueprint-newopp` is the caller: then carry on); no ledger file means no rows | `memory/day-to-day/blueprints-setup.md` (existence only), `memory/state/blueprint-ledger.md` | Setup file, only when it was missing |
| 2 | Look up identifiers: SFDC opp ID and name, SFDC account name, win channel ID, customer email domains, Gmail deal label, Tactical `Deal` value. Propose the opp short name, folder `YYYY-MM_<short-name>` from the opp's created month, Value Framework (Commercial unless you say Enterprise), and any prior opp on the account | Snowflake (SFDC; field names from the SFDC fields table in `memory/day-to-day/blueprints-setup.md`), Notion Tactical schema, Drive folder | Nothing |
| 3 | **Approval 1:** show the identifiers table. No matching Tactical `Deal` option: stop and ask you to add it in Notion (never created by Claude) | | |
| 4 | Create `BLUEPRINT/<opp>/` from the templates (Router, Judgment, Blueprint, Changelog, Proposals, Declined; `sources/` folder), fill the Router header, stamp the current template version, in `Changelog.md` keep only the `v0` entry (the `v{{n}}` block above it is the format for later entries, not an entry), add a ledger row (active, v0); if `memory/state/blueprint-ledger.md` does not exist, first copy `${CLAUDE_PLUGIN_ROOT}/templates/blueprint/ledger.md` there | `${CLAUDE_PLUGIN_ROOT}/templates/blueprint/` | Deal folder, ledger |
| 5 | Pull starting facts: SFDC snapshot (Deal Snapshot fields, prior closed-lost opps), each value written with the field it came from, and firmographic research, each saved as a source file with a roadmap row | Snowflake (field names from the same table), research tools | `sources/`, `Router.md` roadmap |
| 6 | **Approval 2:** propose Deal Snapshot, Account Context and Timeline entries as a numbered list (decision 14 format) | | |
| 7 | Apply what you approved. Run `blueprint-voice` (`blueprint-entry`, with section and target file) on every row going into `Blueprint.md`, after any edit you made; a row it stops on is shown to you before anything is written. v1 in the Blueprint header, `Changelog.md` (new entry in the `v{{n}}` format from the template) and the ledger | | Blueprint, Changelog, ledger |
| 8 | End with `blueprint-read` current mode, then the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md` | | |

**Never writes:** `Judgment.md` content (yours alone), Tactical rows, SFDC.

**When something can't be reached**

| Situation | Behavior |
|---|---|
| Snowflake down | Identifier fields left blank and marked unverified; you can fill them in or rerun |
| No Tactical `Deal` match | Stop at step 3 |
| Account folder missing | Created only after you say yes |
| Research tools down | Skip firmographics, note it; Account Context stays empty |
