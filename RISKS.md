# Risk Register

## Selected Project: CCS Lab Equipment Borrowing Tracker

## Team Risk Decisions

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

**Project-specific risk:** Inconsistent item naming, such as `HDMI` versus `HDMI Cable 1`, can make availability counts inaccurate.

## Active Risk List

| # | Risk | Type | L | I | Score | Response | Owner | Warning sign |
|---|------|------|---|---|-------|----------|-------|--------------|
| 1 | Borrower names or student numbers leak into the public repository | Legal/Privacy | 2 | 3 | 6 | Mitigate: use dummy records, review public files, and exclude secrets and `.env` values | Samuel Angelo Arnaiz | A real name or student number appears in a file or issue |
| 2 | Two users start a borrow for the same item at the same time | Technical | 2 | 3 | 6 | Mitigate: recheck availability and reject duplicate active borrows before saving | Charles Castillo | The same item has multiple active borrow records |
| 3 | A free-tier host resets or loses stored data | Technical | 2 | 3 | 6 | Mitigate: configure persistent storage and document a weekly backup | Charles Castillo | Demo data disappears after a restart or redeployment |
| 4 | Members have too little time because of exams or other deadlines | People | 2 | 3 | 6 | Mitigate: limit scope, assign one active task per member, and split stale work | Charles Castillo | A task has no update for two days |
| 5 | The app falls behind because project knowledge is held by one member | People | 2 | 2 | 4 | Mitigate: pair on core workflows and document setup and decisions | Samuel Angelo Arnaiz | Only one member can explain or run the application |
| 6 | Sprint 1 finishes late because issue priority is unclear | Schedule | 2 | 3 | 6 | Mitigate: keep backlog priority explicit and move only goal-supporting items into the sprint | Charles Castillo | Top-priority items remain in Backlog after kickoff |
| 7 | A lab assistant cannot finish a borrow or return quickly | Schedule | 2 | 2 | 4 | Mitigate: use dropdown selection and one-click return actions, then test with users | Samuel Angelo Arnaiz | A review participant takes more than 15 seconds to complete a core action |
| 8 | The team uses inconsistent item names and cannot count availability correctly | Technical | 2 | 2 | 4 | Mitigate: use a controlled catalog and dropdown values | Charles Castillo | New catalog records use spelling variants for the same item |
| 9 | An unauthorized person marks borrowed equipment as returned | Legal/Privacy | 2 | 3 | 6 | Mitigate: define an authorized-user action and document verification for the later implementation increment | Charles Castillo | A return action is available without a verification or role check |
| 10 | Lab staff disagree about damage responsibility or overdue handling | People | 1 | 2 | 2 | Accept for Sprint 1: keep condition and penalty work out of scope; confirm with interviews | Samuel Angelo Arnaiz | An interview participant asks for damage or penalty fields |

## Sprint Risk Review Rule

The Scrum Master reviews the risk owners and statuses at the Sprint 1 checkpoints. An open risk remains visible until mitigation evidence is reviewed. An owner is assigned only after the team confirms the GitHub account or role responsibility.

## Public Repository Privacy Rules

- Use dummy equipment and borrower records only.
- Do not commit real names or student numbers.
- Do not commit passwords, access tokens, private keys, or `.env` values.
- Summarize interview findings without private responses.
- Obtain explicit permission before collecting or displaying real names.
