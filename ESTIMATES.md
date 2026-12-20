# Estimates

Reference item: Display item name and category was established at 2 points for planning poker. The two-member final vote revised this item to 3 points based on the catalog presentation requirements.

## Estimation Scale

This team uses relative complexity estimates rather than hours:

- **2 points:** Small, focused implementation or documentation work
- **3 points:** Focused catalog or return workflow
- **5 points:** More complex borrowing workflow with validation
- **No unsplit backlog item may be estimated at 13 or more.**

## Planning Poker Results

The current values preserve the estimates in `PROCESS.md` while splitting work into GitHub-sized backlog issues.

| Issue | Epic | Backlog issue | Acceptance criteria | Estimate | Initial status |
| :--- | :--- | :--- | :--- | ---: | :--- |
| #12 | Equipment catalog | Display item name and category | Name and category are visible in the catalog | 3 | To Do |
| #13 | Equipment catalog | Show Available/Borrowed status | Users can distinguish Available and Borrowed items | 5 | To Do |
| #14 | Equipment catalog | Use controlled item naming | Equipment uses consistent names in catalog and selection controls | 5 | To Do |
| #15 | Borrow workflow | Record item and borrower | The selected item and borrower are saved | 5 | To Do |
| #16 | Borrow workflow | Record borrow date and status | Borrow date and active status are saved | 3 | To Do |
| #17 | Borrow workflow | Prevent duplicate active borrows | A second active borrow for the same item is rejected | 5 | To Do |
| #18 | Borrow workflow | Provide fast dropdown entry | The borrow form uses dropdown selection and is quick to use | 3 | To Do |
| #19 | Return workflow | Mark item as returned | The item status changes to Available | 3 | To Do |
| #20 | Return workflow | Record return date | The return date is stored | 5 | To Do |
| #21 | Return workflow | Prevent duplicate returns | An already-returned record cannot be returned twice | 5 | To Do |
| #22 | Privacy and data protection | Protect public personal data | No real names, student numbers, secrets, or `.env` values are committed | 5 | To Do |
| #23 | Privacy and data protection | Verify persistent storage | Storage survives restarts and backup evidence is documented | 5 | To Do |
| #24 | Sprint evidence | Demonstrate backlog and board monitoring | Board shows backlog, active, review, and done states with assignments | 5 | To Do |
| #25 | Sprint evidence | Verify Sprint 1 acceptance evidence | Acceptance criteria and implementation evidence are linked and reviewed | 5 | To Do |
| #26 | Sprint evidence | Record Sprint review and retrospective | Review outcomes and improvement actions are recorded | 5 | To Do |

## Epic Structure

1. Epic: Equipment catalog
2. Epic: Borrow workflow
3. Epic: Return workflow
4. Epic: Privacy and data protection
5. Epic: Sprint evidence and monitoring

## Planning poker discussions

The interim verdict was recorded by Charles Castillo and Samuel Angelo Arnaiz. The table uses the higher score when both members differed, unless the item was unresolved.

| Item | Castillo | Arnaiz | Final | What the discussion uncovered |
|------|--------:|-------:|------:|-------------------------------|
| Display item name and category | 2 | 3 | 3 | The item exceeds the reference view and includes the catalog presentation expectation. |
| Show Available/Borrowed status | 1 | 5 | 5 | Arnaiz's higher score is retained because status rendering and distinction need clear logic and verification. |
| Use controlled item naming | 3 | 5 | 5 | The higher score reflects consistency rules across catalog and selection controls. |
| Record item and borrower | 5 | 2 | 5 | Castillo's higher score is retained because the workflow connects item selection, borrower data, validation, and saving. |
| Record borrow date and status | 3 | 3 | 3 | Both members agree this is a small data-update feature with date and status fields. |
| Prevent duplicate active borrows | 5 | 5 | 5 | Both members agree on the validation and rejection behavior. |
| Provide fast dropdown entry | 3 | 3 | 3 | Both members agree this is a small feature with controlled selections. |
| Mark item as returned | 1 | 3 | 3 | Arnaiz's higher score is retained for the status transition and verification. |
| Record return date | 2 | 5 | 5 | The higher score reflects date storage, update behavior, and testing. |
| Prevent duplicate returns | 5 | 3 | 5 | The higher score reflects duplicate-state validation and rejection. |
| Protect public personal data | 5 | 5 | 5 | Both members agree that privacy review spans repository and issue evidence. |
| Verify persistent storage | 5 | 3 | 5 | The higher score reflects hosting configuration, restart behavior, and backup evidence. |
| Demonstrate backlog and board monitoring | 3 | 5 | 5 | The higher score reflects board setup, status updates, and evidence maintenance. |
| Verify Sprint 1 acceptance evidence | 5 | 5 | 5 | Both members agree this is a repeated review and verification task. |
| Record Sprint review and retrospective | 5 | 5 | 5 | Both members agree this is a moderate documentation and evidence task. |

## Final estimate summary

| Item | Final estimate | Decision basis |
|------|---------------:|----------------|
| Display item name and category | 3 | Castillo and Arnaiz agreed on the catalog presentation requirement. |
| Show Available/Borrowed status | 5 | Arnaiz's higher score was retained because status logic and verification add complexity. |
| Use controlled item naming | 5 | The higher score was retained for consistency across the catalog and controls. |
| Record item and borrower | 5 | Castillo's higher score was retained because the workflow adds validation and saving. |
| Record borrow date and status | 3 | Both members agreed on 3 points. |
| Prevent duplicate active borrows | 5 | Both members agreed on validation and rejection behavior. |
| Provide fast dropdown entry | 3 | Both members agreed on 3 points. |
| Mark item as returned | 3 | Arnaiz's higher score was retained for the status transition and testing. |
| Record return date | 5 | Arnaiz's higher score was retained for date storage and update behavior. |
| Prevent duplicate returns | 5 | Castillo's higher score was retained for duplicate-state validation. |
| Protect public personal data | 5 | Both members agreed on the repository and issue review scope. |
| Verify persistent storage | 5 | Castillo's higher score was retained for hosting, restart, and backup evidence. |
| Demonstrate backlog and board monitoring | 5 | Arnaiz's higher score was retained for setup and evidence maintenance. |
| Verify Sprint 1 acceptance evidence | 5 | Both members agreed on 5 points. |
| Record Sprint review and retrospective | 5 | Both members agreed on 5 points. |

## AI comparison

| Item | Team | External | Who is closer, and why? |
|------|------|---------:|-------------------------|
| Display item name and category | 3 | 2 | The team is closer because the 2-point reference is a baseline, while the final catalog presentation requirement received 3 points. |
| Show Available/Borrowed status | 5 | 2 | The team is closer because status rendering and verification add meaningful logic. |
| Use controlled item naming | 5 | 2 | The team is closer because consistency must apply across the catalog and selection controls. |
| Record item and borrower | 5 | 3 | The team is closer because the workflow adds item-borrower validation and saving. |
| Record borrow date and status | 3 | 2 | The team and external estimate are close, but the team retained 3 because both date and status fields require update behavior. |
| Prevent duplicate active borrows | 5 | 3 | The team is closer because duplicate validation needs state checks and clear error handling. |
| Provide fast dropdown entry | 3 | 2 | The team is slightly more cautious because usability and controlled selection require implementation and testing. |
| Mark item as returned | 3 | 2 | The team is closer because the status transition and verification need testing. |
| Record return date | 5 | 2 | The team is closer because the date update affects the borrow record and item availability. |
| Prevent duplicate returns | 5 | 3 | The team is closer because duplicate-state validation and rejection add complexity. |
| Protect public personal data | 5 | 2 | The team is closer because repository-wide privacy verification covers files and issue evidence. |
| Verify persistent storage | 5 | 3 | The team is closer because hosting configuration and restart or backup evidence can require work. |
| Demonstrate backlog and board monitoring | 5 | 2 | The team is closer because board setup and evidence maintenance require repeated verification. |
| Verify Sprint 1 acceptance evidence | 5 | 2 | The team is closer because acceptance evidence must be linked and reviewed. |
| Record Sprint review and retrospective | 5 | 2 | The team is closer because review outcomes and improvement actions require preparation and evidence. |

## Three biggest Team vs. AI estimate gaps

1. **Record return date:** Team 5 vs. AI 2. The team is closer because it requires a durable transaction update and verification against item availability, not just a simple date field.
2. **Protect public personal data:** Team 5 vs. AI 2. The team is closer because privacy work spans every public file and issue, with repeated review and data-protection evidence.
3. **Demonstrate backlog and board monitoring:** Team 5 vs. AI 2. The team is closer because the task requires a public board state model, dated Sprint fields, assignments, and blocker evidence, not only a short documentation update.

The team also retained higher estimates for several other validation and evidence items, but these three gaps most clearly show that implementation and verification scope differs from the AI's smaller feature-based estimates.

## Estimate Rationale

- Displaying catalog information and status received 3 or 5 points because the team compared them against the reference and found additional presentation or state logic.
- Borrow recording items 4 and 5 are both estimated at 5 and 3 points respectively, based on data relationships and field-update complexity.
- Duplicate-borrow validation remains 5 points because it requires state checking and clear rejection behavior.
- Public-data privacy remains 5 points because it requires repeated repository and issue review.
- Persistent-storage verification remains 5 points because hosting configuration and restart or backup evidence add uncertainty.
- Sprint monitoring and evidence tasks remain 5 points because they require board setup, verification, and review evidence.

## Team Ownership

- Charles Castillo owns Product Owner and priority decisions.
- Samuel Angelo Arnaiz is the Scrum Master and may own privacy and sprint-evidence work.
- The interim final verdict was produced by Charles Castillo and Samuel Angelo Arnaiz. Josh Aron Kalambakal and Kyle Chris Zapanta have not communicated with the team yet; their estimates and ownership will be reconsidered when communication is established.
