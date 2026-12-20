# Team corebuild-se Charter

- **Course:** BSCS 3213L - Software Engineering Laboratory
- **Section:** 9413-AY226
- **Repository:** https://github.com/corebuild-se/se-project
- **Project Board:** https://github.com/orgs/corebuild-se/projects/1

## Vision

For CCS lab assistants and students who need a reliable way to share and track equipment, the CCS Lab Equipment Borrowing Tracker is a web application that shows availability and records borrow and return transactions quickly and accurately, unlike the current paper logbook, which does not provide clear item status, controlled item names, or a digital workflow.

## Users

- Main user: CCS lab assistants who need to lend, return, and monitor lab equipment (to confirm).
- Other users: BSCS students who need to see item availability and request a borrow (to confirm).
- Stakeholders: CCS instructors and the student project team who review privacy and operational behavior (to confirm).

No user interviews have been completed yet. These user groups and needs are current team assumptions to verify in interviews.

## Chosen Project

We selected the CCS Lab Equipment Borrowing Tracker because it provides a small, testable workflow and direct campus feedback opportunities.

## Sprint 1 Goal

Deliver a usable first increment covering the equipment catalog and the borrow/return workflow.

## Success criteria

- A lab assistant or student can find an item by name and confirm whether it is Available or Borrowed.
- A lab assistant or authorized user can record an equipment borrowing transaction.
- A lab assistant or authorized user can mark borrowed equipment as returned.
- The public demo uses dummy data only; real names and student numbers are not committed to the repository.
- Every Sprint 1 issue has an assignee, estimate, acceptance criteria, and status on the project board.

## MVP scope

In scope:

- Display equipment name, category, and availability status (to confirm)
- Let authorized users record an item borrow with borrower, borrow date, and status (to confirm)
- Prevent duplicate active borrows for the same item (to confirm)
- Mark borrowed equipment as returned and record the return date (to confirm)
- Prevent duplicate returns (to confirm)
- Use controlled item names and dropdown selection (to confirm)
- Protect public personal data by using dummy records and excluding secrets
- Demonstrate Sprint 1 board monitoring and review evidence

Out of scope for now:

- Barcode or QR hardware scanning
- Penalties or overdue payment calculations
- Full login or role-based authorization
- Damage claims and condition tracking
- Live reporting or analytics dashboards
- Native mobile applications

## Constraints

- Deadline: Sprint 1 ends December 31, 2026
- Team: Two active members, Charles Castillo and Samuel Angelo Arnaiz, can each make up to 6 hours per day available, subject to school schedules, classes, exams, and school events. Josh Aron Kalambakal and Kyle Chris Zapanta have not communicated with the team yet; their roles and availability remain unconfirmed.
- Tools: GitHub Issues and Projects, Markdown, and a web application stack selected during implementation
- Privacy: The public demo must use dummy records and must not commit real names, student numbers, passwords, tokens, or `.env` values
- Cadence: Two-week sprints with weekday status checks

## Roles

- **Product Owner:** Charles Castillo (@charlescastillo552)
- **Scrum Master:** Samuel Angelo Arnaiz (@Sam-p2)
- **Active developers:** Charles Castillo and Samuel Angelo Arnaiz

Josh Aron Kalambakal and Kyle Chris Zapanta remain on the team roster. Their roles and assignments will be updated after communication is established.

## Working Agreement

| Question | Our Agreement |
| :--- | :--- |
| Where do we talk? | Messenger group chat for quick updates, GitHub Issues for tasks |
| When do we meet? | Quick chat check-in on weekdays at 8:00 PM, longer meetings during lab day |
| How fast do we reply? | Within 24 hours on school days |
| How do we decide? | Discuss first, then majority vote. The Product Owner breaks ties on task priorities. |
| What if someone cannot finish a task? | Tell the Scrum Master at least two days before the deadline |
| What if someone stops contributing? | Talk to the teammate first, then inform the instructor if nothing changes |

## Definition of Done

- [ ] Meets all acceptance criteria written in the GitHub issue
- [ ] Reviewed and verified by at least one other team member
- [ ] All manual and automated tests pass without errors
- [ ] Explicit permission is obtained before collecting or displaying real names
- [ ] No passwords, tokens, private data, student numbers, or `.env` values are in the repository
- [ ] README or related documentation is updated if the implementation changes

## Planning Documents

- [Team roster](TEAM.md)
- [Process plan](PROCESS.md)
- [Estimate log](ESTIMATES.md)
- [Risk register](RISKS.md)
- [Sprint 1 plan](SPRINT1.md)
- [Interview evidence](INTERVIEW.md)

## Team Reflection

1. **Hardest Agile value:** Responding to change over following a plan will be hardest because the team prefers clear, fixed schedules. Feedback will require updating the Kanban board and splitting work into small tasks.
2. **Risk comparison adjustment:** The team rejected an exaggerated cloud auto-scaling risk because the public campus app will serve a small number of users.
3. **Scrum Master response to stuck work:** Samuel will contact a team member whose task remains in progress for more than two days, split or reassign the task, pair developers to debug, or ask the instructor for help.
