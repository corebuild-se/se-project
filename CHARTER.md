# Team corebuild-se Charter

- **Course:** BSCS 3213L - Software Engineering Laboratory
- **Section:** 9413-AY226
- **Repository:** https://github.com/corebuild-se/se-project
- **Project Board:** https://github.com/orgs/corebuild-se/projects/1

## Product Vision

Build a simple CCS Lab Equipment Borrowing Tracker that helps lab assistants and students view equipment availability and record borrow and return transactions quickly and accurately.

## Chosen Project

We selected the CCS Lab Equipment Borrowing Tracker because it provides a small, testable workflow and direct campus feedback opportunities.

## Sprint 1 Goal

Deliver a usable first increment covering the equipment catalog and the borrow/return workflow.

## Sprint 1 Success Criteria

- A lab assistant or student can view equipment by name and availability status.
- A lab assistant or authorized user can record an equipment borrowing transaction.
- A lab assistant or authorized user can mark borrowed equipment as returned.
- The public demo uses dummy data only; real names and student numbers are not committed to the repository.
- Every Sprint 1 issue has an assignee, estimate, acceptance criteria, and status on the project board.

## Sprint 1 Scope

Included:

- Equipment catalog with name, category, and availability status
- Borrow workflow with item, borrower, borrow date, and status
- Return workflow with return date and duplicate-return prevention
- Public-data privacy checks
- Sprint board evidence and monitoring

Excluded until later sprints:

- Barcode or QR scanning
- Penalties or overdue payments
- Login or full authorization system
- Full reporting

## Roles

- **Product Owner:** Charles Castillo (@charlescastillo552)
- **Scrum Master:** Samuel Angelo Arnaiz (@Sam-p2)
- **Developers:** Josh Aron Kalambakal and Kyle Chris Zapanta

GitHub handles for developers must be verified before issue assignment. No handle or issue assignment is invented in this charter.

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
- [ ] AI usage is recorded in `AI_LOG.md`

## Planning Documents

- [Team roster](TEAM.md)
- [Process plan](PROCESS.md)
- [Estimate log](ESTIMATES.md)
- [Risk register](RISKS.md)
- [Sprint 1 plan](SPRINT1.md)
- [Interview evidence](INTERVIEW.md)
- [AI usage log](AI_LOG.md)

## Team Reflection

1. **Hardest Agile value:** Responding to change over following a plan will be hardest because the team prefers clear, fixed schedules. Feedback will require updating the Kanban board and splitting work into small tasks.
2. **Risk the AI exaggerated:** The AI overestimated the need for expensive cloud auto-scaling. The public campus app will serve a small number of users.
3. **Scrum Master response to stuck work:** Samuel will contact a team member whose task remains in progress for more than two days, split or reassign the task, pair developers to debug, or ask the instructor for help.
