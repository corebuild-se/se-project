# Risk Register

## Selected Project: CCS Lab Equipment Borrowing Tracker

## AI Comparison

| Risk | Team decision | Reason |
| :--- | :--- | :--- |
| Privacy exposure of borrower names and student numbers | Agree | Student identifiers are personal data and must not appear in a public repository. |
| Unreturned or overdue equipment not being flagged clearly | Agree | Borrowed items must remain distinguishable from available items. |
| Unauthorized users marking borrowed items as Returned | Agree | Public actions should include a verification or authorization step in a later implementation increment. |
| Complex barcode/QR scanner integration failing on different phones | Disagree | A controlled dropdown list is faster and more reliable for Sprint 1. |
| Small team size causing schedule delays | Agree | A small team needs strict scope and work-in-progress limits. |
| Database reset or data loss on free-tier hosting | Agree | Local or ephemeral storage may be wiped unless persistent storage is configured. |
| Slow data entry compared with a paper logbook | Agree | Borrow and return workflows should use dropdowns and one-click actions. |
| Damage disagreements across multiple borrowers | Unsure | Lab assistant interviews must confirm whether condition notes are required. |

**AI-missed risk:** Inconsistent item naming, such as `HDMI` versus `HDMI Cable 1`, can make availability counts inaccurate.

## Active Risk List

| Risk | Owner | Status | Mitigation / Monitoring action |
| :--- | :--- | :--- | :--- |
| Privacy exposure of borrower personal data | Samuel Angelo Arnaiz | Open | Review public files for names, student numbers, secrets, and `.env` files at each checkpoint. |
| Slow data entry causes lab assistants to abandon the app | Charles Castillo | Open | Verify dropdown and one-click return workflows during the Sprint 1 review. |
| Data loss on free-tier hosting | TBD | Open | Confirm persistent storage and record weekly backup evidence before the demo. |
| Inconsistent item naming | TBD | Open | Use a controlled catalog and dropdown values instead of free-form item names. |
| Unreturned equipment is not visible | TBD | Open | Require clearly labeled Available/Borrowed states and return-date updates. |
| Unauthorized return actions | TBD | Open | Define an authorized-user action before implementation and document verification in the issue. |
| Small-team bandwidth delay | Samuel Angelo Arnaiz | Open | Keep work in progress to one task per member and split or reassign stale work after two days. |
| Damage responsibility disagreement | TBD | Unsure | Ask lab assistants about condition notes during verified interviews. |

## Sprint Risk Review Rule

The Scrum Master reviews the risk owners and statuses at the Sprint 1 checkpoints. An open risk remains visible until mitigation evidence is reviewed. An owner is assigned only after the team confirms the GitHub account or role responsibility.

## Public Repository Privacy Rules

- Use dummy equipment and borrower records only.
- Do not commit real names or student numbers.
- Do not commit passwords, access tokens, private keys, or `.env` values.
- Summarize interview findings without private responses.
- Obtain explicit permission before collecting or displaying real names.
