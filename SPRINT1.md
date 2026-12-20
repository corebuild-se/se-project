# Sprint 1 Plan

Dates: December 18, 2026 - December 31, 2026

Sprint Goal: By the end of Sprint 1, a CCS lab assistant or student can view equipment availability and a lab assistant or authorized user can record and return a borrow using dummy data.

## Capacity notes

- Charles Castillo: Product Owner priorities and lab coordination; allow time for stakeholder decisions and reviews.
- Samuel Angelo Arnaiz: Scrum Master monitoring, board updates, and privacy reviews.
- Josh Aron Kalambakal: No communication was made before Sprint 1 planning; capacity and assignments remain pending.
- Kyle Chris Zapanta: No communication was made before Sprint 1 planning; capacity and assignments remain pending.

## Items

| Issue | Item | Points | Owner |
|-------|------|-------:|-------|
| #12 | Display item name and category | 3 | Charles Castillo |
| #13 | Show Available/Borrowed status | 5 | Samuel Angelo Arnaiz |
| #14 | Use controlled item naming | 5 | Charles Castillo |
| #15 | Record item and borrower | 5 | Charles Castillo |
| #16 | Record borrow date and status | 3 | Samuel Angelo Arnaiz |
| #17 | Prevent duplicate active borrows | 5 | Charles Castillo |
| #18 | Provide fast dropdown entry | 3 | Samuel Angelo Arnaiz |
| #19 | Mark item as returned | 3 | Samuel Angelo Arnaiz |
| #20 | Record return date | 5 | Charles Castillo |
| #21 | Prevent duplicate returns | 5 | Charles Castillo |
| #22 | Protect public personal data | 5 | Samuel Angelo Arnaiz |
| #23 | Verify persistent storage | 5 | Charles Castillo |
| #24 | Demonstrate backlog and board monitoring | 5 | Samuel Angelo Arnaiz |
| #25 | Verify Sprint 1 acceptance evidence | 5 | Charles Castillo |
| #26 | Record Sprint review and retrospective | 5 | Charles Castillo |

**Total points:** 67

## Risks to watch this sprint

- Risk #1 from RISKS.md: borrower privacy can affect every public file and issue, so it matters immediately.
- Risk #2 from RISKS.md: duplicate active borrows could corrupt availability and undermine the core workflow.

- **Sprint:** Sprint 1
- **Dates:** December 18, 2026 - December 31, 2026
- **Process:** Scrum with DevOps habits
- **Goal:** Deliver a usable first increment covering the equipment catalog and borrow/return workflow.

## Scope

Included:

- Display equipment name, category, and availability status
- Record an equipment borrow with item, borrower, borrow date, and status
- Prevent duplicate active borrows
- Mark equipment as returned and record the return date
- Prevent duplicate returns
- Protect private or real personal data
- Demonstrate board monitoring and Sprint evidence

Excluded:

- Barcode or QR hardware integration
- Penalties or overdue payments
- Login or full authorization implementation
- Full reporting or analytics

## Sprint Backlog

The backlog is split into 15 issues under five epics. The detailed estimate and acceptance list is in `ESTIMATES.md`.

### Epic 1: Equipment catalog

- Display item name and category
- Show Available/Borrowed status
- Use controlled item naming

### Epic 2: Borrow workflow

- Record item and borrower
- Record borrow date and status
- Prevent duplicate active borrows
- Provide fast dropdown entry

### Epic 3: Return workflow

- Mark item as returned
- Record return date
- Prevent duplicate returns

### Epic 4: Privacy and data protection

- Protect public personal data
- Verify persistent storage

### Epic 5: Sprint evidence and monitoring

- Demonstrate backlog and board monitoring
- Verify Sprint 1 acceptance evidence
- Record the Sprint review and retrospective

## Definition of Done

- Acceptance criteria are implemented and linked to a GitHub issue.
- Another team member reviews and verifies the work.
- Manual or automated tests pass without errors.
- No real names, student numbers, passwords, tokens, private keys, or `.env` values are committed.
- Documentation is updated if behavior or setup changes.

## Ceremony and Monitoring Schedule

| Date | Activity | Expected evidence |
| :--- | :--- | :--- |
| December 18, 2026 | Sprint kickoff and backlog refinement | Goal, estimates, epic links, and verified owner assignments |
| December 21, 2026 | First progress check | Board status, active issues, blockers, and assignments |
| December 24, 2026 | Mid-sprint checkpoint | At-risk work split or reassigned; privacy checks confirmed |
| December 28, 2026 | Review readiness check | Acceptance criteria and implementation evidence verified |
| December 31, 2026 | Sprint review and retrospective | Done issues, demo evidence, open risks, and improvement notes |

## Board Workflow

- Initial state: `To Do`
- Active state: `In Progress`
- Verification state: `Review`
- Finished state: `Done`

The Project Board must remain public. Every Sprint 1 issue must have:

- A real, verified assignee
- An estimate field
- Acceptance criteria
- A Sprint field set to Sprint 1
- A current status
- A link to its parent epic issue

## Scrum Master Monitoring

Samuel Angelo Arnaiz will:

- Maintain the schedule and checkpoint evidence.
- Facilitate backlog refinement and keep estimates current.
- Review stale work and blockers.
- Keep work in progress limited to one active task per member.
- Contact a member after a task remains in progress for more than two days.
- Preserve issue links and assignee names as attributable evidence.

## Sprint Completion Rule

Sprint 1 is complete only after the catalog and core borrow/return actions work end to end with dummy data and the work is reviewed and recorded on the public project board.
