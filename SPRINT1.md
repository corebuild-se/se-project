# Sprint 1 Plan

Dates: December 18, 2026 - December 31, 2026

Sprint Goal: By the end of Sprint 1, a CCS lab assistant or student can view equipment availability and a lab assistant or authorized user can record and return a borrow using dummy data.

## Capacity notes

- Sprint 1 is intentionally limited to a small, 15-point slice because only two of the four team members are currently active.
- Charles Castillo: Product Owner priorities and lab coordination reduce feature capacity. Charles can make up to 6 hours per day available, subject to school schedules, classes, exams, and school events.
- Samuel Angelo Arnaiz: Scrum Master monitoring, board updates, and privacy reviews reduce feature capacity. Samuel can make up to 6 hours per day available, subject to school schedules, classes, exams, and school events.
- Josh Aron Kalambakal: No communication was made before Sprint 1 planning; availability, capacity, and assignments remain unconfirmed.
- Kyle Chris Zapanta: No communication was made before Sprint 1 planning; availability, capacity, and assignments remain unconfirmed.

## Items

| Issue | Item | Points | Owner |
|-------|------|-------:|-------|
| #12 | Display item name and category | 2 | Charles Castillo |
| #13 | Show Available/Borrowed status | 5 | Samuel Angelo Arnaiz |
| #15 | Record item and borrower | 5 | Charles Castillo |
| #19 | Mark item as returned | 3 | Samuel Angelo Arnaiz |

**Total points:** 15 (Charles: 7; Samuel: 8)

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
- Record the selected item and borrower
- Mark a borrowed item as returned and make it available again
- Use dummy data only; never commit real names, student numbers, credentials, or other private data

Excluded:

- The 11 deferred stories listed below
- Barcode or QR hardware integration
- Penalties or overdue payments
- Login or full authorization implementation
- Full reporting or analytics

## Sprint Backlog

Sprint 1 commits only to the four issues below, a small vertical slice for viewing availability, recording a borrow, and marking it returned. The detailed estimates and acceptance criteria for all stories remain in `ESTIMATES.md`.

### Sprint 1 commitment

- #12 Display item name and category (2 points)
- #13 Show Available/Borrowed status (5 points)
- #15 Record item and borrower (5 points)
- #19 Mark item as returned (3 points)

**Total:** 15 points (Charles: 7; Samuel: 8)

### Deferred to a later sprint

- #14 Use controlled item naming
- #16 Record borrow date and status
- #17 Prevent duplicate active borrows
- #18 Provide fast dropdown entry
- #20 Record return date
- #21 Prevent duplicate returns
- #22 Browse equipment without exposing borrower details (privacy safeguards remain mandatory)
- #23 View the current status of a borrow
- #24 Search the equipment catalog by name
- #25 Filter equipment by category and availability
- #26 View return details for borrowed equipment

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

Sprint 1 is complete when the four committed stories provide the agreed catalog, borrow-recording, and return slice using dummy data, the work is reviewed, and the committed issues are recorded on the public project board. Privacy safeguards apply throughout, even though issue #22 is deferred. Duplicate-borrow prevention, return-date recording, and the other deferred acceptance criteria are not promised in this sprint.
