# Sprint 1 Planning Poker Log

## Estimation Scale

This team uses relative complexity estimates rather than hours:

- **2 points:** Small, focused implementation or documentation work
- **3 points:** Focused catalog or return workflow
- **5 points:** More complex borrowing workflow with validation
- **No unsplit backlog item may be estimated at 13 or more.**

## Planning Poker Results

The current values preserve the estimates in `PROCESS.md` while splitting work into GitHub-sized backlog issues.

| Epic | Backlog issue | Acceptance criteria | Estimate | Initial status |
| :--- | :--- | :--- | ---: | :--- |
| Equipment catalog | Display item name and category | Name and category are visible in the catalog | 2 | To Do |
| Equipment catalog | Show Available/Borrowed status | Users can distinguish Available and Borrowed items | 2 | To Do |
| Equipment catalog | Use controlled item naming | Equipment uses consistent names in catalog and selection controls | 2 | To Do |
| Borrow workflow | Record item and borrower | The selected item and borrower are saved | 3 | To Do |
| Borrow workflow | Record borrow date and status | Borrow date and active status are saved | 2 | To Do |
| Borrow workflow | Prevent duplicate active borrows | A second active borrow for the same item is rejected | 3 | To Do |
| Borrow workflow | Provide fast dropdown entry | The borrow form uses dropdown selection and is quick to use | 2 | To Do |
| Return workflow | Mark item as returned | The item status changes to available | 2 | To Do |
| Return workflow | Record return date | The return date is stored | 2 | To Do |
| Return workflow | Prevent duplicate returns | An already-returned record cannot be returned twice | 2 | To Do |
| Privacy and data protection | Protect public personal data | No real names, student numbers, secrets, or `.env` values are committed | 2 | To Do |
| Privacy and data protection | Verify persistent storage | Storage survives restarts and backup evidence is documented | 2 | To Do |
| Sprint evidence | Demonstrate backlog and board monitoring | Board shows backlog, active, review, and done states with assignments | 2 | To Do |
| Sprint evidence | Verify Sprint 1 acceptance evidence | Acceptance criteria and implementation evidence are linked and reviewed | 2 | To Do |
| Sprint evidence | Record Sprint review and retrospective | Review outcomes and improvement actions are recorded | 2 | To Do |

## Epic Structure

Create one epic issue for each epic below, then link every backlog issue to its parent epic.

1. Epic: Equipment catalog
2. Epic: Borrow workflow
3. Epic: Return workflow
4. Epic: Privacy and data protection
5. Epic: Sprint evidence and monitoring

## Issue Metadata Checklist

For each of the 15 backlog issues:

- Add the acceptance criteria above to the issue body.
- Add a `Parent: #<epic issue>` line.
- Set `Estimate` to 2 or 3 points.
- Set `Sprint` to Sprint 1.
- Set status to `To Do` at Sprint 1 kickoff.
- Assign the issue to a verified GitHub account.
- Keep work in progress limited to one active issue per member.

## Estimate Rationale

- Catalog and return issues remain at 2 points because they are focused views or data updates.
- Recording and validating a borrow remains at 3 points for its more complex data and duplicate prevention behavior.
- Privacy, storage evidence, and sprint monitoring remain at 2 points because they are focused checks or documentation tasks.

## Assignment Rule

- Charles Castillo may own Product Owner or priority decisions.
- Samuel Angelo Arnaiz is the documented Scrum Master and may own privacy and sprint-evidence work.
- Josh Aron Kalambakal and Kyle Chris Zapanta are developers, but their GitHub handles must be verified before implementation issues are assigned.
