---
name: blueprint-template
description: Change the master deal Blueprint templates in the plugin fork - draft the change, check it against the ownership map, show literal new and old wording for approval, push it with a template-changelog entry and Migration step, then offer to apply the migration to every active Blueprint in one approval list. Use when the user says "change the blueprint template", "add <section or field> to all blueprints", or "update the master template".
---

# Blueprint Template

**Triggers:** "change the blueprint template", "add <section/field> to all blueprints", "update the master template".

**Rules**
- Before the first real Blueprint exists, a change amends v1 with no migration; after that, every change is a new version with a Migration step.
- A new fact type gets exactly one owning section in the ownership map.
- A section that is removed or renamed gets a migration that moves its content; old values go to each deal's Changelog. Nothing is deleted.
- A new label or source type is added in the same push to every place that checks it (lint known labels, Router and source type lists).

**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Read the templates and `template-changelog.md` in the fork clone | Nothing |
| 2 | Draft the change; check it against the ownership map; list every other file it touches | Nothing |
| 3 | **Approval:** show the literal new wording, with the old wording below it, for each file | |
| 4 | Write the change; add a `template-changelog.md` entry (Files, What changed, Migration), or amend v1 | Fork clone |
| 5 | Commit by explicit path, push, `claude plugin update`, diff the installed files against the clone | Fork |
| 6 | Offer the apply-to-all pass; on yes, run the migration on every active ledger row updated within 60 days, one combined approval list; closed and quieter Blueprints catch up through "update this" (decision 4) | Each deal's Blueprint, Changelog, ledger |

**Never:** pushes without your yes; commits files it didn't change; deletes content in a migration.

**Ends with:** the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md`. One line per deal touched by the apply-to-all pass.

**When something can't be reached:** push fails: the change stays committed locally and the step is reported, not retried silently. A deal folder missing during apply-to-all: that deal is skipped and named.
