# Team corebuild-se

- **Course:** BSCS 3213L — Software Engineering Laboratory
- **Section:** 9413-AY226
- **Repository:** https://github.com/corebuild-se/se-project
- **Project Board:** https://github.com/orgs/corebuild-se/projects/1
- **Documents:** [Charter](CHARTER.md) | [Team Roster](TEAM.md) | [Process](PROCESS.md) | [Estimates](ESTIMATES.md) | [Risks](RISKS.md) | [Sprint 1](SPRINT1.md) | [User Interviews](INTERVIEW.md) | [AI Usage Log](AI_LOG.md)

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
- **Developers:** Charles Castillo, Samuel Angelo Arnaiz, Josh Aron Kalambakal, Kyle Chris Zapanta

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
- [ ] AI usage is recorded in AI_LOG.md

## Team Reflection
1. **Which Agile value from the Manifesto will be hardest for your team, and why?**
   Responding to change over following a plan will be the hardest value for our team because we prefer clear, step-by-step instructions and fixed schedules. When user feedback asks us to change features mid-sprint, we will need to carefully update our Kanban board and break the new requests into small, clear tasks so nobody feels overwhelmed.

2. **Which risk did the AI get wrong or exaggerate, and how did you know?**
   The AI exaggerated the risk of needing expensive cloud auto-scaling and heavy server load handling for thousands of concurrent users. We knew this was exaggerated because our app will only be used by a few dozen BSCS students and lab assistants on the UPHSD Molino campus at any given time.

3. **What will your Scrum Master do if a task is stuck in In Progress for too long?**
   If a task stays in In Progress for more than two days without updates, the Scrum Master (Samuel) will message the assigned member to ask what is blocking them. Together, they will either split the task into smaller steps, pair up to debug the problem, or ask the instructor for guidance during lab hours.





