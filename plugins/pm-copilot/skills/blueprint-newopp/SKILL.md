---
name: blueprint-newopp
description: Start the Blueprint for a new opportunity on an account that already has a closed one - set up the new folder through Create, read the prior opp's Blueprint in full (including its Close-out and Judgment), and propose what carries over section by section, labelled "(prior opp)" and cited to the prior opp's sources, for approval. Use when Create hands off because the account has only closed opps, or when the user says "new opp on <account>".
---

# Blueprint New Opp

**Trigger:** handed off by `blueprint-create` when the account has only closed opps in the ledger; "new opp on <account>".

**Carry-over rules by section**

| Section | Rule |
|---|---|
| 2 Deal Snapshot | Not carried; comes fresh from the new opp in SFDC |
| 3 People | Carried, `(prior opp)`. Role tags (EB, Champion) **not** carried: they're judged per deal |
| 4 Account Context | Carried, `(prior opp)`; research items refreshed by Create |
| 5 Mantra | Not carried |
| 6 Evidence logs | Not carried. Each old Before and Negative Consequence entry becomes a Discovery Gap: "re-confirm prior pain: <finding>" |
| 7 MEDDPICC, 8 Buying and Paper, 12 Customer Commitments, 13 Risks | Not carried |
| 9 Scope and Commercials | Only for an add-on after a win: what they already bought, `(prior opp)` |
| 10 Competition | Carried as history, `(prior opp)`: who was in it, who won |
| 11 Tech Stack, 15 Partner Context | Carried, `(prior opp)` |
| 14 Timeline | Not carried; the router's prior-opp link covers it |
| 16 Close-out | Not carried; read as input for everything above |
| `Judgment.md` | Never carried automatically. Your old bullets are shown; you pick any to bring over |

**Citing carried facts:** cite the prior opp's source file by relative path and label the fact `(prior opp)`, e.g. `CFO: Jane Doe (prior opp) [../2025-03_new-business/sources/2025-04-02_external-call_disco.md L88]`. The label comes off as soon as a source on this opp confirms the fact. When there are several prior opps, read only the most recent closed one in full; older ones only through its Close-out section and prior-opp link. Carry-over items go in one approval list, grouped by section.

**Steps**

| # | Step | Writes |
|---|---|---|
| 1 | Create runs its identifiers approval and folder setup; the router's prior-opp link points to the most recent closed opp | Folder, ledger |
| 2 | Read the prior opp in full (`blueprint-read` current mode, plus its Close-out section and `Judgment.md`) | Nothing |
| 3 | Build carry-over proposals per the rules table, cross-folder citations labelled `(prior opp)` | `Proposals.md` |
| 4 | Show your old `Judgment.md` bullets; you pick any to carry | |
| 5 | Approval list (carry-over plus Create's starting facts); apply; v1 | Blueprint, Judgment, Changelog, ledger |

**Never:** edits the prior opp's folder; carries role tags, Judgment bullets or deal-stage facts without your approval.

**Ends with:** the closing line in `${CLAUDE_PLUGIN_ROOT}/references/closing-line.md`.

**When something can't be reached:** prior opp folder missing: continue as a plain Create and say so.
