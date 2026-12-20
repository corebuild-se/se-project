# Our Process

This document summarizes the process decision. The exact Week 3 planning artifacts are [CHARTER.md](CHARTER.md), [ESTIMATES.md](ESTIMATES.md), [RISKS.md](RISKS.md), and [SPRINT1.md](SPRINT1.md).

## Choosing a process

| Question | Idea 1: CCS Computer Lab Seat Reservation Board | Idea 2: CCS Lab Equipment Borrowing Tracker |
| :--- | :--- | :--- |
| Are requirements fixed and well understood? | Partially — basic seat booking is clear, but room rules and time limits need student feedback. | Partially — basic borrow/return tracking is clear, but penalty or overdue rules may change. |
| Could a failure harm people or break the law? | Low physical harm, but storing student names and student numbers must follow RA 10173 (Data Privacy Act). | Low physical harm, but storing borrower names and student numbers must follow RA 10173 (Data Privacy Act). |
| Will requirements change as users try it? | Yes, students and lab assistants may request changes to booking time slots or room filters. | Yes, lab assistants may ask for new item categories or simpler return workflows after testing. |
| Can users give us feedback often? | Yes, BSCS classmates and lab assistants are on campus every week and can test every sprint. | Yes, BSCS students and lab assistants can test prototypes directly during weekly lab classes. |
| Will it run as a live online service? | Yes, it will run as a web app accessible on campus browsers and phones. | Yes, it will run as a web app used by lab assistants and students during class hours. |

## Our decision
- **We will use:** Scrum with DevOps habits, with 2-week sprints.
- **Why it fits our project:** Both project ideas have small initial features that can be built incrementally and improved every two weeks using direct feedback from UPHSD Molino classmates and lab assistants. Because both ideas collect student names and student numbers, we will add extra privacy checks under RA 10173 by getting explicit permission from users before collecting or listing their names (including interview participants), displaying a clear consent notice on forms, and keeping private student records out of our public GitHub repository.

## Sprint dates
- **Sprint 0:** December 12, 2026 – December 17, 2026
- **Sprint 1:** December 18, 2026 – December 31, 2026
- **Sprint 2:** January 4, 2027 – January 17, 2027

## Sprint 1 Product Backlog

| Epic | Product backlog item | Acceptance criteria | Owner | Initial points |
| :--- | :--- | :--- | :--- | :--- |
| Equipment catalog | Display lab equipment and availability status | Equipment name, category, and status are visible; users can distinguish Available and Borrowed items; no real personal data is shown | TBD - GitHub issue | 3 |
| Borrow workflow | Record an equipment borrowing transaction | A borrow action records the item, borrower, borrow date, and status; duplicate active borrows for the same item are prevented | TBD - GitHub issue | 5 |
| Return workflow | Mark borrowed equipment as returned | A return action updates the item's status and return date; an already-returned item cannot be returned twice | TBD - GitHub issue | 3 |
| Privacy | Protect personal data in the public repository | The demo uses dummy records only; names and student numbers are masked or excluded; no secrets or `.env` values are committed | TBD - GitHub issue | 2 |
| Sprint evidence | Demonstrate Sprint 1 monitoring | The project board shows backlog, active work, review, and done states; assignments and progress updates are attributable to the active members | Samuel Angelo Arnaiz | 2 |

**Estimation rationale:** 3 points represents a focused catalog or return view, 5 points represents the more complex borrow workflow with validation, and 2 points represents a small documentation or privacy-hardening task. Estimates use relative complexity and remain adjustable during backlog refinement.

### Sprint 1 Scope

The sprint is limited to the three core workflows: view the equipment catalog, record a borrow, and record a return. Barcode scanning, penalties, login, payment, and full reporting are excluded until later sprints.

### Sprint 1 Goal and Completion Rule

The sprint is complete when the catalog and the core borrow/return actions work end to end with dummy data, and the work is reviewed and recorded on the GitHub project board. Story-point estimates and owners must be finalized by the Product Owner and Scrum Master during backlog refinement.

### Sprint 1 Schedule and Progress Monitoring

| Date | Ceremony or monitoring activity | Expected evidence |
| :--- | :--- | :--- |
| December 18, 2026 | Sprint 1 kickoff and backlog refinement | Sprint goal, backlog estimates, and owner assignments confirmed |
| December 21, 2026 | First progress check | Board status, active items, and blockers reviewed |
| December 24, 2026 | Mid-sprint checkpoint | At-risk work split or reassigned; privacy checks confirmed |
| December 28, 2026 | Review readiness check | Acceptance criteria and implementation evidence verified |
| December 31, 2026 | Sprint review and retrospective | Done items, demo evidence, open risks, and improvement notes recorded |

The Scrum Master will review the GitHub project board at each checkpoint. A task with no update for more than two days is marked as blocked in the team discussion and the assigned member is contacted. Work-in-progress should remain limited to one active task per member. The board should use Backlog, In Progress, Review, and Done states, with issue links and assignee names as evidence.

## Risk review

### Idea 1: CCS Computer Lab Seat Reservation Board
| Risk proposal | Agree / Disagree / Unsure | Our reason |
| :--- | :--- | :--- |
| 1. Double-booking race condition when two students reserve the same PC at the exact same second | Agree | If two users click reserve simultaneously without a database lock or status check, the same PC could be assigned twice. |
| 2. Privacy exposure of student names and student numbers (RA 10173 Data Privacy Act) | Agree | Our repository is public, and displaying full student numbers publicly on the board would violate student privacy. |
| 3. Students reserving PCs and not showing up ("ghost reservations") | Agree | Without an auto-cancel or check-in rule, reserved seats stay locked even when nobody uses them. |
| 4. High server load requiring expensive cloud auto-scaling | Disagree | Only a small number of CCS students on one campus will use the app, so a free-tier host is more than enough. |
| 5. Small team size (2–4 members) causing schedule delays during exam weeks | Agree | With fewer members right now, any absence or overlapping coursework can delay sprint tasks. |
| 6. Scope creep from adding complex features like live PC remote monitoring | Agree | Trying to connect directly to lab PC operating systems is too complex for a one-semester student project. |
| 7. Inaccurate lab room schedules causing students to book seats during actual classes | Unsure | We need to interview lab assistants first to see how often class schedules change each week. |
| 8. Lack of user adoption if students prefer just walking into the lab | Agree | If the booking form takes too many steps, students will ignore the app and walk in anyway. |

- **Additional project risk:** Accidental commit of test databases or `.env` files containing real classmate names and student numbers into our public GitHub repository.
- **Top 3 Risks & How We Will Reduce Them:**
  1. **Risk:** Privacy exposure of student names and student numbers (RA 10173) | **Fix:** Get explicit permission before displaying student names, mask student numbers on the public board, add a consent checkbox on the booking form, and use only dummy data in GitHub.
  2. **Risk:** Small team bandwidth causing missed sprint deadlines | **Fix:** Keep Sprint 1 focused strictly on basic CRUD seat booking and limit work-in-progress to 1 task per member.
  3. **Risk:** Double-booking the same PC station | **Fix:** Re-check seat availability on the backend right before saving a reservation and block duplicate bookings for the same time slot.

### Idea 2: CCS Lab Equipment Borrowing Tracker
| Risk proposal | Agree / Disagree / Unsure | Our reason |
| :--- | :--- | :--- |
| 1. Privacy exposure of borrower names and student numbers (RA 10173 Data Privacy Act) | Agree | Student numbers and borrower logs are personal data and must be protected from public viewing. |
| 2. Unreturned or overdue equipment not being flagged clearly | Agree | If borrowed items blend in with available items, lab assistants will still lose track of cables and remotes. |
| 3. Unauthorized users marking borrowed items as "Returned" | Agree | Without a simple verification step or assistant login, anyone could clear a borrow record prematurely. |
| 4. Complex barcode/QR hardware scanner integration failing on different phones | Disagree | We do not need camera barcode scanning; a simple dropdown list of labeled lab items is faster and more reliable. |
| 5. Small team size causing schedule delays if someone gets sick | Agree | Having a small team means we must keep our feature list simple and finish core features early. |
| 6. Database reset or data loss on free-tier hosting | Agree | Some free hosting platforms wipe local SQLite files on restart unless persistent storage is configured. |
| 7. Lab assistants finding the web form slower than writing on a paper logbook | Agree | If logging a borrow takes more than 15 seconds, lab assistants will go back to using paper. |
| 8. Disagreements on who damaged an item when multiple students borrowed it | Unsure | We will ask lab assistants during interviews whether they need a condition notes field on return. |

- **Additional project risk:** Inconsistent item naming (e.g., typing "HDMI" vs "HDMI Cable 1") makes it hard to count available equipment accurately.
- **Top 3 Risks & How We Will Reduce Them:**

| Risk | Owner | Status | Monitoring action |
| :--- | :--- | :--- | :--- |
| Privacy exposure of borrower personal data (RA 10173) | Samuel Angelo Arnaiz | Open | Review public files for names, student numbers, secrets, and `.env` files at each checkpoint |
| Slow data entry causing lab assistants to abandon the app | Charles Castillo | Open | Verify dropdown and one-click return workflows during the Sprint 1 review |
| Data loss on free-tier hosting | TBD - GitHub issue | Open | Confirm persistent storage and weekly backup evidence before the demo |

**Sprint risk review rule:** The owner checks the risk at least once per progress checkpoint. Open risks remain visible until evidence confirms that the mitigation has been implemented and reviewed.

