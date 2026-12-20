# Estimates

Reference item: #12 Display item name and category = 2 points. In the December 20, 2026 planning-poker vote, Castillo and Arnaiz both voted 2, so the final estimate remains 2.

## Estimation Scale

This team uses relative complexity estimates rather than hours:

- **2 points:** Small, focused implementation or documentation work
- **3 points:** Focused catalog or return workflow
- **5 points:** More complex borrowing workflow with validation
- **No unsplit backlog item may be estimated at 13 or more.**

## Planning Poker Results

Current estimates follow the team decisions recorded below. GitHub issue estimates #23, #24, and #26 were updated to match the latest vote revision; confirm board values separately when board access is available.

| Issue | Epic | Backlog issue | Acceptance criteria | Estimate | Initial status |
| :--- | :--- | :--- | :--- | ---: | :--- |
| #12 | Equipment catalog | Display item name and category | Name and category are visible in the catalog | 2 | To Do |
| #13 | Equipment catalog | Show Available/Borrowed status | Users can distinguish Available and Borrowed items | 5 | To Do |
| #14 | Equipment catalog | Use controlled item naming | Equipment uses consistent names in catalog and selection controls | 5 | To Do |
| #15 | Borrow workflow | Record item and borrower | The selected item and borrower are saved | 5 | To Do |
| #16 | Borrow workflow | Record borrow date and status | Borrow date and active status are saved | 3 | To Do |
| #17 | Borrow workflow | Prevent duplicate active borrows | A second active borrow for the same item is rejected | 5 | To Do |
| #18 | Borrow workflow | Provide fast dropdown entry | The borrow form uses dropdown selection and is quick to use | 3 | To Do |
| #19 | Return workflow | Mark item as returned | The item status changes to Available | 3 | To Do |
| #20 | Return workflow | Record return date | The return date is stored | 5 | To Do |
| #21 | Return workflow | Prevent duplicate returns | An already-returned record cannot be returned twice | 5 | To Do |
| #22 | Equipment catalog | Browse equipment without exposing borrower details | Equipment details are visible while borrower names and student numbers remain hidden | 5 | To Do |
| #23 | Borrow workflow | View the current status of a borrow | Active and returned records show their current status | 2 | To Do |
| #24 | Equipment catalog | Search the equipment catalog by name | Matching equipment shows category and availability; no matches are clear | 3 | To Do |
| #25 | Equipment catalog | Filter equipment by category and availability | Visible equipment matches the selected category and availability filters | 5 | To Do |
| #26 | Return workflow | View return details for borrowed equipment | Returned records show the return date and current availability | 2 | To Do |

## Epic Structure

1. Epic: Equipment catalog
2. Epic: Borrow workflow
3. Epic: Return workflow
4. Epic: Privacy and data protection
5. Epic: Sprint evidence and monitoring

## Planning poker discussions

The final verdict was recorded by Charles Castillo and Samuel Angelo Arnaiz on December 20, 2026. When their votes differed, the higher score was used. Both members voted 2 for reference item #12.

| Item | Castillo | Arnaiz | Final | What the discussion uncovered |
|------|--------:|-------:|------:|-------------------------------|
| Display item name and category | 2 | 2 | 2 | Both members agreed on the 2-point reference estimate. |
| Show Available/Borrowed status | 1 | 5 | 5 | Arnaiz's higher score is retained because status rendering and distinction need clear logic and verification. |
| Use controlled item naming | 3 | 5 | 5 | The higher score reflects consistency rules across catalog and selection controls. |
| Record item and borrower | 5 | 2 | 5 | Castillo's higher score is retained because the workflow connects item selection, borrower data, validation, and saving. |
| Record borrow date and status | 3 | 3 | 3 | Both members agree this is a small data-update feature with date and status fields. |
| Prevent duplicate active borrows | 5 | 5 | 5 | Both members agree on the validation and rejection behavior. |
| Provide fast dropdown entry | 3 | 3 | 3 | Both members agree this is a small feature with controlled selections. |
| Mark item as returned | 1 | 3 | 3 | Arnaiz's higher score is retained for the status transition and verification. |
| Record return date | 2 | 5 | 5 | The higher score reflects date storage, update behavior, and testing. |
| Prevent duplicate returns | 5 | 3 | 5 | The higher score reflects duplicate-state validation and rejection. |
| Browse equipment without exposing borrower details | 5 | 5 | 5 | Both members voted 5 after reconsidering the privacy-safe catalog behavior. |
| View the current status of a borrow | 2 | 2 | 2 | The second vote confirmed the smaller status-view scope; GitHub issue #23 now matches the final estimate. |
| Search the equipment catalog by name | 2 | 3 | 3 | Arnaiz's higher vote was retained; GitHub issue #24 now matches the final estimate. |
| Filter equipment by category and availability | 5 | 2 | 5 | Castillo's higher vote was retained; the current issue estimate is 5. |
| View return details for borrowed equipment | 2 | 2 | 2 | Both members voted 2; GitHub issue #26 now matches the final estimate. |

## Final estimate summary

| Item | Final estimate | Decision basis |
|------|---------------:|----------------|
| Display item name and category | 2 | Both members voted 2 for the reference item on December 20, 2026. |
| Show Available/Borrowed status | 5 | Arnaiz's higher score was retained because status logic and verification add complexity. |
| Use controlled item naming | 5 | The higher score was retained for consistency across the catalog and controls. |
| Record item and borrower | 5 | Castillo's higher score was retained because the workflow adds validation and saving. |
| Record borrow date and status | 3 | Both members agreed on 3 points. |
| Prevent duplicate active borrows | 5 | Both members agreed on validation and rejection behavior. |
| Provide fast dropdown entry | 3 | Both members agreed on 3 points. |
| Mark item as returned | 3 | Arnaiz's higher score was retained for the status transition and testing. |
| Record return date | 5 | Arnaiz's higher score was retained for date storage and update behavior. |
| Prevent duplicate returns | 5 | Castillo's higher score was retained for duplicate-state validation. |
| Browse equipment without exposing borrower details | 5 | Current estimate recorded in GitHub issue #22; individual votes are not documented. |
| View the current status of a borrow | 2 | Second vote was 2 from both members; GitHub issue #23 now matches. |
| Search the equipment catalog by name | 3 | Final estimate follows the higher vote (2, 3); GitHub issue #24 now matches. |
| Filter equipment by category and availability | 5 | Final estimate follows the higher vote (5, 2), matching GitHub issue #25. |
| View return details for borrowed equipment | 2 | Both members voted 2; GitHub issue #26 now matches. |

## AI Comparison

This table compares the final team estimates with the earlier GitHub Copilot estimate pass for the same eight backlog items. The AI pass used the item titles and acceptance criteria plus the 2-point reference item, without the team vote values. The three largest gaps are explained below.

| Item | Team final | AI (GitHub Copilot) | Who is closer, and why? |
|------|-----------:|--------------------:|-------------------------|
| #12 Display item name and category (reference) | 2 | 2 | Tie: the team and AI use the same 2-point reference item. |
| #13 Show Available/Borrowed status | 5 | 2 | Team: the status distinction affects availability decisions and needs consistent state behavior and verification. |
| #14 Use controlled item naming | 5 | 2 | Team: consistent names must be enforced across the catalog and selection controls. |
| #15 Record item and borrower | 5 | 3 | Team: saving the borrow links item and borrower data and requires validation. |
| #16 Record borrow date and status | 3 | 2 | Team: the story updates both date and active-status fields. |
| #17 Prevent duplicate active borrows | 5 | 3 | Team: duplicate detection needs a state check and clear rejection behavior. |
| #18 Provide fast dropdown entry | 3 | 2 | Team: the acceptance criteria include quick entry within the borrow workflow. |
| #19 Mark item as returned | 3 | 2 | Team: return changes the item status and needs verification. |

### Three estimate gaps

1. **#13, status: team 5 vs AI 2.** The AI estimate treats status as a small display change. The team estimate better fits the required distinction between Available and Borrowed and the need to keep it consistent with borrow state.
2. **#14, controlled naming: team 5 vs AI 2.** The AI estimate assumes a simple list of names. The team estimate accounts for enforcing consistent names in both the catalog and selection controls.
3. **#15, record item and borrower: team 5 vs AI 3.** The AI estimate gives less weight to the relationship between the selected item and borrower. The team estimate includes validation and saving the connected borrow record.

## Estimate Rationale

- Catalog display (#12) is the 2-point reference item; status and controlled item naming (#13 and #14) are 5 points because they add state and consistency rules.
- Borrow recording items 4 and 5 are both estimated at 5 and 3 points respectively, based on data relationships and field-update complexity.
- Duplicate-borrow validation remains 5 points because it requires state checking and clear rejection behavior.
- Privacy-safe catalog browsing (#22) is estimated at 5 points in the current issue.
- Final estimates are #23 = 2, #24 = 3, #25 = 5, and #26 = 2. GitHub issues #23, #24, and #26 have been updated to match.
- Search and filter stories (#24 and #25) include empty-result or combined-filter behavior in addition to displaying catalog data.

## Team Ownership

- Charles Castillo owns Product Owner and priority decisions.
- Samuel Angelo Arnaiz is the Scrum Master and may own privacy and sprint-evidence work.
- The interim final verdict was produced by Charles Castillo and Samuel Angelo Arnaiz. Josh Aron Kalambakal and Kyle Chris Zapanta have not communicated with the team yet; their estimates and ownership will be reconsidered when communication is established.
