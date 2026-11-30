# Template changelog: deal Blueprints

Versions of the master templates in this folder, newest first. The newest entry is the current version; Create Blueprint stamps it into a new Blueprint's header. "Update this" on an existing Blueprint applies every Migration step newer than that Blueprint's template version, in order, oldest first. Entries older than the oldest template version on any live ledger row may move to `_archive/`; nothing is deleted. Not copied into deal folders.

## v2 (2026-11-29)

**Files:** `Proposals.md`, `Router.md`, `Judgment.md`

**What changed:** removed the `**Queued:** <n>` line; skills count the items waiting from the table rows instead (no stored count to keep up to date). Removed the "New sources" group: a source is saved when it is pulled, after the user's yes to its list and cost, so none waits for approval. Removed the "SFDC update suggestions" group: SFDC changes are Tactical tasks. Groups renumbered 1 to 5. An approved Tactical task that could not be pushed stays in group 5 marked "approved, not pushed". `Router.md`: a source's mark is its newest row by Date and time, not by place in the table. `Judgment.md`: the example citation uses the current `chat` source file name.

**Migration:** in `Proposals.md`, delete the `**Queued:** <n>` line. If the "New sources" table holds any row, show it to the user and stop; otherwise delete that section. Do the same for the "SFDC update suggestions" table. Renumber the groups 1 to 5 and replace the intro paragraph with the template's. In `Router.md`, replace the line under "Source roadmap" with the template's. `Judgment.md`: none (example line only).

## v1 (2026-11-16)

**Files:** `Router.md`, `Judgment.md`, `Blueprint.md`, `Changelog.md`, `Proposals.md`, `Declined.md`, `source.md`

**What changed:** initial templates. Amended while v1 is open: verbatim-quote convention in Evidence Logs (`Blueprint.md`, section 6).

**Migration:** none (first version).

<!-- Entry format for later versions:

## v{{n}} ({{YYYY-MM-DD}})

**Files:** {{templates changed}}

**What changed:** {{section or field, old → new}}

**Migration:** {{steps "update this" applies to an existing Blueprint, or "none"}}

-->
