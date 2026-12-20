# Team corebuild-se

- **Course:** BSCS 3213L — Software Engineering Laboratory
- **Section:** 9413-AY226
- **Repository:** https://github.com/corebuild-se/se-project
- **Project Board:** https://github.com/orgs/corebuild-se/projects/1
- **Documents:** [Charter](CHARTER.md) | [Team Roster](TEAM.md) | [Process](PROCESS.md) | [Estimates](ESTIMATES.md) | [Risks](RISKS.md) | [Sprint 1](SPRINT1.md) | [User Interviews](INTERVIEW.md)

## Project Charter

### Vision
Build a simple CCS Lab Equipment Borrowing Tracker that helps lab assistants and students view equipment availability and record borrow and return transactions quickly and accurately.

### Sprint 1 Goal
Deliver a usable first increment covering the equipment catalog and the borrow/return workflow.

### Sprint 1 Success Criteria
- A lab assistant or student can view equipment by name and availability status.
- A lab assistant or authorized user can record an equipment borrowing transaction.
- A lab assistant or authorized user can mark borrowed equipment as returned.
- The public demo uses dummy data only; real names and student numbers are not committed to the repository.
- Every Sprint 1 issue has an assignee, estimate, acceptance criteria, and status on the project board.

## Working Agreement
- **Sprint 1 Product Owner:** Charles Castillo (@charlescastillo552)
- **Sprint 1 Scrum Master:** Samuel Angelo Arnaiz (@Sam-p2)
- **Active Developers:** Charles Castillo and Samuel Angelo Arnaiz
- **Communication Pending:** Josh Aron Kalambakal and Kyle Chris Zapanta have not communicated with the team yet. Their roles and assignments will be updated once communication is established.

| Question | Our Agreement |
| :--- | :--- |
| Where do we talk? | Messenger group chat for quick updates, GitHub Issues for tasks |
| When do we meet? | Quick chat check-in on weekdays at 8:00 PM, longer meetings during lab day |
| How fast do we reply? | Within 24 hours on school days |
| How do we decide? | Discuss first, then majority vote. The Product Owner breaks ties on task priorities. |
| What if someone can't finish a task? | Tell the Scrum Master at least 2 days before the deadline |
| What if someone stops contributing? | Talk to the teammate first to check what is wrong, then inform the instructor if nothing changes |

## Definition of Done
- [ ] Meets all acceptance criteria written in the GitHub issue
- [ ] Reviewed and verified by at least one other team member
- [ ] All manual and automated tests pass without errors
- [ ] Explicit user permission is obtained before collecting or displaying any real names, and no passwords, tokens, or private data are in the repo
- [ ] README or related documentation is updated if anything changed

## Team Reflection
1. **Which Agile value from the Manifesto will be hardest for your team, and why?**
   Responding to change over following a plan will be the hardest value for our team because we prefer clear, step-by-step instructions and fixed schedules. When user feedback asks us to change features mid-sprint, we will need to carefully update our Kanban board and break the new requests into small, clear tasks so nobody feels overwhelmed.

2. **Which initial risk estimate was exaggerated, and how did you know?**
   Cloud auto-scaling was exaggerated because the app will serve only a few dozen BSCS students and lab assistants on the UPHSD Molino campus at any given time.

3. **What will your Scrum Master do if a task is stuck in In Progress for too long?**
   If a task stays in In Progress for more than two days without updates, the Scrum Master (Samuel) will message the assigned member to ask what is blocking them. Together, they will either split the task into smaller steps, pair up to debug the problem, or ask the instructor for guidance during lab hours.

## Planning Reflection

1. **Which estimate is your team least sure about, and why?**
   The borrow-workflow estimate is least certain because item ownership, borrower consent, duplicate prevention, and the eventual authorization approach may change after interviews and implementation testing.

2. **Which risk worries you most, and what will its owner do this sprint?**
   Privacy exposure worries the team most. Samuel Angelo Arnaiz will review public files and issue content for real names, student numbers, secrets, and `.env` values at every Sprint 1 checkpoint. This matters because public issues and documentation can expose personal data even when the demo uses only dummy records.

3. **If Sprint 1 falls behind, what will the team cut or change first?**
   The team will cut later-sprint features and return to the catalog plus the core borrow and return workflows, preserving tested acceptance criteria before adding authorization, reporting, or hardware integrations. We will keep only work that fits the team capacity and protects the Sprint Goal.
