# Blueprint setup values

Private values the Blueprint skills read at runtime. This file lives in your memory folder at `memory/day-to-day/blueprints-setup.md` and is never committed to the plugin. Before running `blueprint-create` again, fill in every `{{blank}}` in the Setting and Field columns and the table name in the SFDC fields heading. Leave the `{{deal_folder_root}}` label in the first row as it is: it is the value's name, which other files refer to. Where a value already lives in another memory file, this file points there.

### Paths

| Value | Setting |
|---|---|
| `{{deal_folder_root}}` | `{{full path to the folder that holds one folder per account}}` |
| Ledger | `memory/state/blueprint-ledger.md` |
| Company email domain (internal vs external calls) | `{{your company email domain}}` |

### Sources (pointers)

| Need | Where |
|---|---|
| Call transcripts, query rules, load timing | `memory/day-to-day/transcripts-and-data.md`, source 1 |
| Internal-call notes database | Same file, source 2 |
| Hand-saved `.docx` transcripts | Same file, "Hand-saved transcripts" |
| Tactical schema and card rules | `memory/day-to-day/tactical.md` |
| Voice rules | `memory/voice.md` |

### SFDC fields (`{{Snowflake table that holds opportunities}}`)

Fill in the Field column with the field your org uses for each row. Where a standard field and a custom field both exist, use the one you actually manage and see in Salesforce.

| Blueprint use | Field | Input or your output |
|---|---|---|
| Opportunity ID / name | `{{field}}` | Input |
| Stage | `{{field}}` | Input |
| Products in scope | `{{field}}` | Input |
| Segment | `{{field}}` | Input |
| Win channel | `{{field}}` | Input |
| Opp created month (folder name) | `{{field}}` | Input |
| Close date | `{{field}}` | Your output (stored as entered; your read goes in Judgment.md) |
| Forecast category | `{{field}}` | Your output |
| Amount | `{{field}}` | Your output |
| Prior closed-lost opps | `{{closed flag, won flag, lost reason and lost reason notes fields}}` on the same account | Input |
| Opp owner (you) | `{{owner field}}` = `{{your owner ID}}` | Input |

Every Blueprint skill that pulls SFDC data reads this table (Create steps 2 and 5, Intake `sfdc-snapshot`, Close out step 2). A new field goes here first.

Not Blueprint content: manager or L2 forecast-judgement fields. Do not add them to this table.

Your team: the opp owner plus the internal participants on the deal's calls.

### Gmail

One label per deal, named after the account. The exact label name is stored in each deal's router header and confirmed at creation. Search: that label, plus `*@<customer domain>`.

Exclude from every Blueprint Gmail search: `{{labels to leave out, written as -label:<name>, or none}}`

### Changelog
