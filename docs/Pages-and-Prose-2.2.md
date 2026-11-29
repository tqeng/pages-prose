# Project Iteration 2.2 – Full Documentation and Prototype

## Introduction

**Project Name** Pages & Prose  
**Team Number** 8  
**Team Members** Jeffray Zhang, Liam West, Muskaan Sengupta, Tina Kaus, Arya Holmukhe  
**Course** DIGT2107 Practice of Software Development  
**Instructor** Dr. May Haidar  
**Due Date** November 29, 2026

Pages & Prose lets readers find a book, save it to a shelf, track their reading, and discuss it with other readers. For this iteration, we used our ITR2.1 prototype to document which features work and which still need development. The user manual uses the same sample book and demo readers as our tests.

## Requirement to Test Case Traceability

We kept the requirement IDs from 1.2. In our 2.1 test plan, security, reliability, and privacy had the local IDs NFR1, NFR2, and NFR3. In the full project requirements, these are NFR4, NFR5, and NFR8. FR14 covers verified authors. We assigned FR15–FR17 to following readers, reporting content, and moderation so each of those earlier use cases has a test.

### Functional Requirements (FR)

| Requirement ID | Requirement Description | User Story / Use Case | Test Case ID | Prototype Coverage |
| --- | --- | --- | --- | --- |
| FR1 | Register with a unique email, sign in, and sign out to end the session. | Account lifecycle | TC-001 | Demo reader selector only. Account service pending. |
| FR2 | View public profiles and reviews. Edit your own display name and bio. Reject a blank name and keep the saved profile. | Profile management | TC-002, TC-026 | Profile editor and review list. Public profile lookup exists in the service. Browsing another profile through the UI remains unverified. |
| FR3 | Search by title or author and open book details. Show all books for a blank search and a message when no books match. | US2 / UC-01 | TC-003 | Discover and View book. Sample covers use placeholders. |
| FR4 | Add, move, or remove a book. Keep one primary status per reader and book. Record a date when marked Completed and clear it when the status changes. Support custom shelves. | US3 / UC-02 | TC-004, TC-011 | Want to Read, Currently Reading, Completed, and My shelves. Custom shelves pending. |
| FR5 | Save whole pages from 0 to the known page total. Calculate progress as current page ÷ total pages × 100. Disable tracking for missing or zero totals. At the last page, prompt the reader to mark the book Completed. | US4 / UC-03 | TC-005, TC-011 | Current page, Save progress, and completion prompt |
| FR6 | Publish, edit, and delete your own ratings and reviews. Browse public reviews on book pages and reader profiles. | US5 / UC-04, UC-05 | TC-002, TC-006, TC-009, TC-026 | Community reviews, profile reviews, and demo ownership checks |
| FR7 | Start a thread or reply in a book’s forum. Show the author and posting time. Keep replies with their parent thread. | US7 / UC-07 | TC-007 | Book discussion and Reply to |
| FR8 | Mark a post as a spoiler and identify its page or percentage. Hide the text until the reader chooses to reveal it. | US8 / UC-07 | TC-008, TC-012 | Contains spoilers and Reveal spoiler implemented. Page/percentage labels pending. |
| FR9 | Open a supported EPUB. Create, revisit, or delete private passage notes. Keep saved notes if an import fails. If sharing is enabled, hide a shared note until the reader reaches the passage. | US10 | TC-013 | EPUB reader and notes pending |
| FR10 | Filter completed books by year or date range. Show the total and counts by genre and author. | US11 / UC-09 | TC-014 | Completion dates exist. Summary screen pending. |
| FR11 | Accept overall ratings from 0.25 to 5 in quarter-star steps. Allow optional prose, character, and plot ratings and content warnings. Keep older reviews readable. | US5, US6 / UC-04, UC-05 | TC-006, TC-015 | Overall quarter-stars implemented. Extra fields and migration checks pending. |
| FR12 | Create a buddy-read group for a book. Invite readers and let them accept or decline. Limit group discussions to accepted members. | Buddy reads | TC-016 | Group creation, invitations, and member discussion pending |
| FR13 | Rank recommendations by review count, highest first. Break ties by title and link each result to its book. | Recommendations | TC-017 | Ranked discovery list pending |
| FR14 | Let authors apply for verification for a book. An admin approves the application. Label the author’s posts in that book’s forum. | US9 | TC-018 | Author application and forum badge pending |
| FR15 | Follow or unfollow another reader. Show public activity in the feed and suggest readers based on follows and shelved books. Keep private history hidden. | US1 / UC-06 | TC-019 | Follow list, suggestions, and feed pending |
| FR16 | Report a review, thread, or reply. Confirm receipt and add it to the admin queue. Keep the content visible until an admin makes a decision. | UC-08 | TC-020 | Report action and queue pending |
| FR17 | Let admins inspect reports, dismiss them, hide or remove content, or warn a user. Record each decision. | UC-10 | TC-020 | Moderation queue and decision history pending |

### Non-Functional Test Coverage

| Requirement ID | Requirement Description | Test Case ID | Prototype Feature |
| --- | --- | --- | --- |
| NFR1 · Performance | With 100 books and one active user, at least 19 of 20 searches and 19 of 20 shelf updates finish within 2 seconds from submission to displayed result. | TC-021 | Discover and shelf updates |
| NFR2 · Usability | Adding from Book Details takes at most three actions. At least four of five first-time readers independently search, add, and update status within three minutes. | TC-022 | Discover → Book Details → My shelves |
| NFR3 · Accessibility | Every core control has a visible label or accessible name, supports keyboard input, and shows focus. Errors and status changes are understandable without colour. | TC-023 | Navigation, search, forms, spoiler controls |
| NFR4 · Security | Protected operations enforce ownership. Password storage uses a dedicated password-hashing function and logout invalidates the session. Public text renders safely. | TC-001, TC-006, TC-009, TC-026 | Account service pending. Demo ownership rules and review display available. |
| NFR5 · Reliability | Saved records survive reopening. A failed write preserves the last saved state and shows an error without a success message. | TC-010 | Storage adapter and UI save feedback |
| NFR6 · Maintainability | Presentation, rules, and storage have distinct modules. Changing adapters requires no edits to either search or shelf UI. | TC-024 | UI, reading service, storage adapters |
| NFR7 · Scalability | For the persistent version, at least 95% of searches and shelf updates finish within 3 seconds with 10,000 books and 50 concurrent users over 5 minutes. Application error rate is below 1%. | TC-025 | Future shared catalogue and storage |
| NFR8 · Privacy | Only the owner can retrieve their shelves, progress, imported books, private notes, and summaries. Public profiles, reviews, and book discussions can be read by the community. Group discussions require accepted membership. | TC-004, TC-013, TC-014, TC-016, TC-019, TC-026 | Demo shelf isolation available. Shared-system privacy pending. |

### Use Case Descriptions

| Use case | Actor and starting condition | Main flow and outcome | Alternate outcome |
|---|---|---|---|
| UC-01 · Find a book | Guest or reader opens Discover | Enter an author or title, select a match, then read its details, reviews, and discussion. | No match shows a message. Clearing the query restores all books. |
| UC-02 · Organize a shelf | Reader opens a book | Choose a primary status and add the book. Change the status or remove the entry through its details. | Re-adding or moving a book leaves one entry. Each reader manages their own copy. |
| UC-03 · Record progress | Reader has shelved a book | Enter a page, save, and read the percentage. At the last page, choose whether to mark Completed. | Out-of-range or fractional input preserves the previous page. Unknown totals disable entry. |
| UC-04 · Publish a review | Reader opens a book | Enter a rating and review, save, then edit or delete the same review. | Invalid rating is rejected. Other readers cannot change it. |
| UC-05 · Browse reviews | Guest or reader opens a book | Read published ratings and text. Optional sub-ratings appear under the overall rating when available. | An empty book displays that it has no reviews. |
| UC-06 · Follow a reader | Signed-in reader visits another public profile | Follow the reader, open the feed, then unfollow to stop future activity appearing. | The feed excludes private records. |
| UC-07 · Discuss a book | Reader opens the book’s forum | Create a thread or choose a parent and reply. A contributor can flag a spoiler. A viewer can reveal that post. | A reply cannot attach to a thread from another book. |
| UC-08 · Report content | Signed-in reader can see a contribution | Select the contribution, submit a report, and receive confirmation. An admin can open the report. | If the content disappeared, report its current state to the reader. |
| UC-09 · View statistics | Reader opens their personal statistics | Select a range. Count completed books in it and group by genre and author. | An empty range shows zero completions. |
| UC-10 · Moderate a report | Admin opens an outstanding report | Inspect the content, choose an action, and resolve the report with a recorded decision. | An admin can dismiss a report or resolve one whose content was already removed. |

## Detailed Test Cases

We used Alice and Bob as our demo readers. Our catalogue has five books, including *Pride and Prejudice* (b1, 432 pages), *Frankenstein* (b2), and *Unknown Pages* (b5).

In 2.1, TC-002 through TC-009 passed. TC-001 was blocked because the prototype did not have account registration or sign-in. TC-010 checked that saved records survived reopening and a failed save. For 2.2, we reran the core reading rules in Node.js 24.22.3 using a fresh MemoryStore. Each actual result lists what we checked. Browser results from 2.1 are marked separately.

### TC-001 – Authentication and session security

| Field | Details |
| --- | --- |
| Test Case ID | TC-001 |
| Title | Authentication and session security |
| Related Req | FR1, NFR4 |
| Preconditions | Account service, unused email, two independent sessions |
| Steps | 1. Register, repeat the email, try an incorrect password, sign in correctly, sign out, then repeat an ordinary protected operation using the ended session.<br>2. Inspect the test account’s password-storage configuration. |
| Expected Result | Unique account created, duplicates and bad credentials rejected, password hashed, ended session denied. |
| Actual Result | The selector switches between demo identities. Registration, password storage, and server sessions are pending. |
| Status | Blocked |

### TC-002 – Edit profile and retain community reviews

| Field | Details |
| --- | --- |
| Test Case ID | TC-002 |
| Title | Edit profile and retain community reviews |
| Related Req | FR2, FR6 |
| Preconditions | Alice owns a public review |
| Steps | 1. Set display name to Alice A and bio to Bio.<br>2. Read the profile, then try saving a whitespace-only name. |
| Expected Result | New fields appear, the review remains, and the blank edit is rejected. |
| Actual Result | Recorded in 2.1. Service rerun confirmed the saved review retained 4.25 stars and a blank name was rejected. |
| Status | Pass |

### TC-003 – Search by title or author

| Field | Details |
| --- | --- |
| Test Case ID | TC-003 |
| Title | Search by title or author |
| Related Req | FR3 |
| Preconditions | Five-book fixture, guest access |
| Steps | 1. Search PRIDE, Austen, zzzzzz, and a space.<br>2. Open the matching book. |
| Expected Result | Title and author each find *Pride and Prejudice*. No match shows an empty state. Blank returns five books. |
| Actual Result | Recorded in 2.1. Service rerun returned 1, 1, 0, and 5 matches, respectively. |
| Status | Pass |

### TC-004 – Shelf changes and reader privacy

| Field | Details |
| --- | --- |
| Test Case ID | TC-004 |
| Title | Shelf changes and reader privacy |
| Related Req | FR4, NFR8 |
| Preconditions | Alice and Bob have separate demo records |
| Steps | 1. As Alice add b1 to Want to Read, then move it to Currently Reading.<br>2. As Bob remove b1 from Bob’s shelf, then check Alice’s record. |
| Expected Result | Alice has one entry. Bob’s removal leaves Alice’s entry intact. |
| Actual Result | Recorded in 2.1. Bob’s request for Alice’s shelf was also rejected by the service. |
| Status | Pass |

### TC-005 – Progress calculations and validation

| Field | Details |
| --- | --- |
| Test Case ID | TC-005 |
| Title | Progress calculations and validation |
| Related Req | FR5 |
| Preconditions | Alice has shelved b1 |
| Steps | 1. Save pages 0, 216, and 432.<br>2. Try −1, 433, 1.5, a nonnumeric value, and a string through the service.<br>3. Check the saved page. |
| Expected Result | Valid values give 0%, 50%, and 100%. Invalid inputs are rejected and page 432 remains. |
| Actual Result | The rerun confirmed all listed values and preservation of page 432. The original case also passed in 2.1. |
| Status | Pass |

### TC-006 – Create, edit, and delete a review

| Field | Details |
| --- | --- |
| Test Case ID | TC-006 |
| Title | Create, edit, and delete a review |
| Related Req | FR6, FR11, NFR4 |
| Preconditions | Alice and Bob selected in turn |
| Steps | 1. Alice publishes a 4-star review and edits it to 4.25.<br>2. Bob attempts to edit/delete Alice’s review.<br>3. Alice deletes it. |
| Expected Result | One updated review, both of Bob’s changes rejected, and Alice’s deletion removes it. |
| Actual Result | Recorded in 2.1. Ownership was checked under demo identities. |
| Status | Pass |

### TC-007 – Book-specific threads and replies

| Field | Details |
| --- | --- |
| Test Case ID | TC-007 |
| Title | Book-specific threads and replies |
| Related Req | FR7 |
| Preconditions | Two distinct books available |
| Steps | 1. Create a b1 thread, add a reply to its ID, inspect the parent, author and posting time, then inspect b2. |
| Expected Result | Thread and reply belong to b1. Reply links to its parent. No b1 contributions appear on b2. |
| Actual Result | Recorded in 2.1. Rerun confirmed parent ID, timestamp, and an empty b2 discussion. |
| Status | Pass |

### TC-008 – Hide and reveal spoilers

| Field | Details |
| --- | --- |
| Test Case ID | TC-008 |
| Title | Hide and reveal spoilers |
| Related Req | FR8 |
| Preconditions | A flagged b1 post exists |
| Steps | 1. Read the discussion, explicitly reveal that post, then read it again with no revealed posts. |
| Expected Result | Text is hidden, visible once selected, and hidden on a fresh view. |
| Actual Result | Recorded in 2.1. The hidden response omitted the post text. |
| Status | Pass |

### TC-009 – Display reader-entered review text safely

| Field | Details |
| --- | --- |
| Test Case ID | TC-009 |
| Title | Display reader-entered review text safely |
| Related Req | FR6, NFR4 |
| Preconditions | Browser prototype and a sample review |
| Steps | 1. Enter a review containing markup as plain text.<br>2. Open the book page and inspect how the text is rendered. |
| Expected Result | Reader-entered markup displays literally and cannot execute as page content. |
| Actual Result | Recorded in 2.1. The team recorded literal rendering and no execution. Browser check was not rerun for this report. |
| Status | Pass |

### TC-010 – Data persistence and error handling

| Field | Details |
| --- | --- |
| Test Case ID | TC-010 |
| Title | Data persistence and error handling |
| Related Req | NFR5 |
| Preconditions | Storage adapter with saved shelf, page, and review. A simulated write failure is available. |
| Steps | 1. Save all three, reopen from stored JSON, simulate a failed update, and compare disk, memory, and UI feedback with the last successful save. |
| Expected Result | All records return. Failed write preserves both copies, displays an error, and shows no success message. |
| Actual Result | 2.1 recorded successful reload and preservation after a simulated disk-full error. User-visible error feedback during that failure remains unverified. |

### TC-011 – Completion dates, unknown page totals, and custom shelves

| Field | Details |
| --- | --- |
| Test Case ID | TC-011 |
| Title | Completion dates, unknown page totals, and custom shelves |
| Related Req | FR4, FR5 |
| Preconditions | Alice has b1 and b5 on her shelf |
| Steps | 1. Save b1’s last page.<br>2. Inspect the prompt, choose Completed, then move it back.<br>3. Try saving page 0 on b5.<br>4. Create a custom shelf and add b1. |
| Expected Result | Completion requires confirmation and sets a date that clears on moving away. Unknown totals disable tracking. Custom membership preserves primary status. |
| Actual Result | Service checks passed for setting/clearing the date and rejecting progress on b5. Source includes the confirmation prompt and disabled field. Custom shelves are pending. |
| Status | Partial |

### TC-012 – Page and percentage spoiler labels

| Field | Details |
| --- | --- |
| Test Case ID | TC-012 |
| Title | Page and percentage spoiler labels |
| Related Req | FR8 |
| Preconditions | Spoiler-enabled thread with a known page count |
| Steps | 1. Mark a post with a page and a second post with a percentage.<br>2. View both from another reader, then reveal only one. |
| Expected Result | Both thresholds display without exposing the text. Only the selected post opens. |
| Actual Result | The existing flag supports explicit reveal. It stores no page or percentage. |
| Status | Pending |

### TC-013 – Import an EPUB and save passage notes

| Field | Details |
| --- | --- |
| Test Case ID | TC-013 |
| Title | Import an EPUB and save passage notes |
| Related Req | FR9, NFR8 |
| Preconditions | Valid EPUB, unreadable file, two readers |
| Steps | 1. Import the valid file, select a passage, save a note, reopen the passage, and try the unreadable file.<br>2. Check access as the second reader, then delete as owner.<br>3. If sharing is enabled, try before and after reaching the passage. |
| Expected Result | Note reopens at the passage, bad import shows an error and preserves it, private note stays owner-only, and deletion removes it. Shared text is gated by progress. |
| Actual Result | EPUB import and passage notes are backlog features. |
| Status | Pending |

### TC-014 – Reading summaries by date range

| Field | Details |
| --- | --- |
| Test Case ID | TC-014 |
| Title | Reading summaries by date range |
| Related Req | FR10, NFR8 |
| Preconditions | Alice has two Austen classics completed within the range and one completion outside it. Bob has a separate history. |
| Steps | 1. Filter Alice’s summary to the range, then to an empty year.<br>2. Switch to Bob. |
| Expected Result | First view shows two completions, two Classics, and two Austen books. Empty year shows zero. Bob sees only his summary. |
| Actual Result | Saved completion dates provide inputs for the planned summary. |
| Status | Pending |

### TC-015 – Quarter-star ratings and optional review fields

| Field | Details |
| --- | --- |
| Test Case ID | TC-015 |
| Title | Quarter-star ratings and optional review fields |
| Related Req | FR11 |
| Preconditions | One older review without optional fields |
| Steps | 1. Open the older review.<br>2. Save overall scores 0.25 and 5.<br>3. Try 0, 4.1, and 5.25.<br>4. Add and clear optional sub-ratings and a warning, then reopen. |
| Expected Result | Valid bounds accepted and invalid scores rejected. Optional values display under the overall rating. Omitting them leaves a readable review. |
| Actual Result | TC-006 confirmed 4.25. Full boundary, optional-field, and compatibility checks remain pending. |
| Status | Partial |

### TC-016 – Buddy-read invitations and group access

| Field | Details |
| --- | --- |
| Test Case ID | TC-016 |
| Title | Buddy-read invitations and group access |
| Related Req | FR12, NFR8 |
| Preconditions | Creator plus two invited readers, one book |
| Steps | 1. Create a group, invite both readers, accept one invitation and decline the other.<br>2. Try reading and posting as each reader and as a guest. |
| Expected Result | Creator and accepted reader can participate. Declined, pending, and guest readers cannot retrieve the discussion. |
| Actual Result | No group or invitation workflow in the documented prototype. |
| Status | Pending |

### TC-017 – Rank books by review count

| Field | Details |
| --- | --- |
| Test Case ID | TC-017 |
| Title | Rank books by review count |
| Related Req | FR13 |
| Preconditions | A has two reviews. B and C each have one. |
| Steps | 1. Open recommendations, record order, select C, then add two reviews to C and refresh. |
| Expected Result | Initial order A, B, C. Selecting C opens its details. Updated order C, A, B. |
| Actual Result | Catalogue discovery currently uses search. |
| Status | Pending |

### TC-018 – Verify an author for a book

| Field | Details |
| --- | --- |
| Test Case ID | TC-018 |
| Title | Verify an author for a book |
| Related Req | FR14 |
| Preconditions | Admin, unverified author, two book forums |
| Steps | 1. Apply for book A, approve as admin, and post in A and B.<br>2. Try approving as an ordinary reader. |
| Expected Result | Relevant author is identified in A’s forum. No unrelated book endorsement or non-admin approval. |
| Actual Result | Author verification and badges are backlog features. |
| Status | Pending |

### TC-019 – Follow readers and view public activity

| Field | Details |
| --- | --- |
| Test Case ID | TC-019 |
| Title | Follow readers and view public activity |
| Related Req | FR15, NFR8 |
| Preconditions | Bob has a public review and a private shelf. Alice has a shelf matching a suggested reader. |
| Steps | 1. Inspect suggestions, follow Bob, open the feed, unfollow him, and publish a new public review as Bob. |
| Expected Result | Suggestions use eligible information. Alice sees Bob’s public activity while following him. His private shelf stays hidden and later activity stops appearing after unfollow. |
| Actual Result | Follow list, feed, and suggestions await implementation. |
| Status | Pending |

### TC-020 – Report content and record a moderation decision

| Field | Details |
| --- | --- |
| Test Case ID | TC-020 |
| Title | Report content and record a moderation decision |
| Related Req | FR16, FR17 |
| Preconditions | Reader, admin, and sample review, thread, and reply |
| Steps | 1. Report one of each.<br>2. Confirm visibility before moderation.<br>3. Dismiss one, hide another, and warn the third author.<br>4. Open the queue as a reader.<br>5. Repeat with already-removed content. |
| Expected Result | Reports identify their targets. Only admins can open the queue. Decisions are recorded, removal affects visibility, and an unavailable target is identified. |
| Actual Result | Reporting and moderation have defined use cases but no execution evidence. |
| Status | Pending |

### TC-021 – Search and shelf response times

| Field | Details |
| --- | --- |
| Test Case ID | TC-021 |
| Title | Search and shelf response times |
| Related Req | NFR1 |
| Preconditions | Record browser, hardware, and build. Seed 100 books and one reader. |
| Steps | 1. Time 20 searches and 20 shelf updates from submit until the result appears.<br>2. Count each operation type separately. |
| Expected Result | At least 19 of 20 in each set finish within 2 seconds. |
| Actual Result | No timing series supplied. The five-book service run does not measure this target. |

### TC-022 – First-time reader tasks

| Field | Details |
| --- | --- |
| Test Case ID | TC-022 |
| Title | First-time reader tasks |
| Related Req | NFR2 |
| Preconditions | Five first-time readers and a clean starting state for each |
| Steps | 1. Ask each to find a named book, add it, and change its status.<br>2. Record time, actions from Book Details to add, and any help. |
| Expected Result | Add takes at most three actions. At least four readers finish independently within three minutes. |
| Actual Result | No participant results or peer comments supplied. |

### TC-023 – Keyboard navigation, labels, and feedback

| Field | Details |
| --- | --- |
| Test Case ID | TC-023 |
| Title | Keyboard navigation, labels, and feedback |
| Related Req | NFR3 |
| Preconditions | Desktop browser, keyboard, and accessibility inspector |
| Steps | 1. Navigate discovery, details, shelf, profile, review, and spoiler controls using the keyboard.<br>2. Check names and visible focus.<br>3. Trigger a validation error without relying on colour. |
| Expected Result | All core controls are named, reachable, operable, and visibly focused. Text or another non-colour cue communicates state and errors. |
| Actual Result | UI source includes labels and a live status region. Full keyboard and focus review awaits execution. |

### TC-024 – Replace the storage adapter

| Field | Details |
| --- | --- |
| Test Case ID | TC-024 |
| Title | Replace the storage adapter |
| Related Req | NFR6 |
| Preconditions | Same catalogue and acceptance inputs with two storage adapters |
| Steps | 1. Review module imports, substitute the alternate adapter at initialization, then repeat the same search, shelf change, and reopen checks.<br>2. Record changed files. |
| Expected Result | Module responsibilities stay distinct. Both runs agree and search/shelf UI components require no edits. |
| Actual Result | Tagged source separates UI, rules, and storage. Rules ran with MemoryStore. A full UI comparison across adapters remains pending. |

### TC-025 – Concurrent searches and shelf updates

| Field | Details |
| --- | --- |
| Test Case ID | TC-025 |
| Title | Concurrent searches and shelf updates |
| Related Req | NFR7 |
| Preconditions | Shared persistent build, seeded 10,000-book catalogue, 50 test users, and recorded environment |
| Steps | 1. Run a five-minute mix of searches and shelf updates.<br>2. Record request counts, latency per operation, and application errors. |
| Expected Result | At least 95% of each operation completes within 3 seconds and fewer than 1% of all operations return application errors. |
| Actual Result | No shared backend or load measurements in the supplied release. |

### TC-026 – Public profiles and private reader records

| Field | Details |
| --- | --- |
| Test Case ID | TC-026 |
| Title | Public profiles and private reader records |
| Related Req | FR2, FR6, NFR4, NFR8 |
| Preconditions | Two authenticated accounts with a public profile/review and private records |
| Steps | 1. As Bob open Alice’s public profile and review.<br>2. Try saving changes to her profile, shelf, review, and note.<br>3. Check access to her progress, EPUB, and summary. |
| Expected Result | Public material is readable. Each private read or unauthorized write is denied and Alice’s original records remain intact. |
| Actual Result | The service rejected the cross-reader shelf read and review edits in TC-004/006. Secure accounts and several private record types are pending. |
| Status | Blocked for authenticated end-to-end coverage |

## Issues and Resolutions

| Finding | Effect on a reader | Disposition |
|---|---|---|
| Demo identities share browser storage. | Selecting Alice or Bob demonstrates separate records, but someone with access to the same browser can select either identity. | Open. Real accounts, server-enforced ownership, and session invalidation are required before claiming secure privacy. Retest TC-001 and TC-026. |
| Spoiler settings store a yes/no flag. | A reader can reveal a post but cannot see how far into the book it discusses. | Basic hiding and reveal were verified. Add a page or percentage field and run TC-012. |
| Extra shelf and review controls are absent. | A reader can change primary status and overall rating. Custom organization, detailed ratings, and warnings are pending. | Keep implemented behavior covered by TC-004/006. Complete TC-011/015 when the controls exist. |
| Malformed saved JSON requires a local storage reset in this release. | The prototype can fail to reopen damaged browser data. | Open. The failed-write test covers preservation of valid data. Recovery from already-corrupt data needs a separate fix and test. |

## User Manual

### Start the prototype

1. Open the Team 8 repository and select the **ITR2.2** tag to use the version described here. Download or clone it and open a terminal in the folder containing `package.json`.
2. With Node.js 22 or later installed, run `npm start`. Open <http://127.0.0.1:3000> in your browser.
3. Leave **Demo reader** on **Guest** to browse. Choose **Alice** or **Bob** to save changes. Use sample information. These identities share storage in the same browser.

### Find a book and track your reading

1. In **Discover**, enter `Austen` under **Search by title or author** and select **Search**. Choose **View book** on *Pride and Prejudice*. A search with no matches displays a message. Clear the field and search again to see the full catalogue.
2. Choose **Alice**, set **Reading status** to **Currently Reading**, and select **Add to shelf**. Enter `216` under **Current page** and select **Save progress**. The book shows **50% complete**.
3. Open **My shelves** to check the saved page. Choose **Manage book** to continue. At page 432, save progress, choose **Completed**, and select **Update shelf** to record the completion date. Changing back to **Currently Reading** clears the date.
4. Choose **Remove from shelves** to remove the entry. For a book with an unknown total, such as *Unknown Pages*, page entry is disabled. For a known total, enter a whole number between zero and the last page.

### Write a review, edit your profile, and discuss a book

1. On the book page, find **Community reviews**. Enter a rating such as `4.25`, write your review, and select **Save review**. Edit the same form to revise your review or use **Delete my review** to remove it.
2. Open **Profile**, edit **Display name** and **About you**, and select **Save profile**. Your saved reviews appear below. Select a book title there to return to its page.
3. Under **Book discussion**, leave **Reply to** on **New thread** to start a conversation, or choose an existing thread to reply. Enter **Discussion text**, select **Contains spoilers** if appropriate, and choose **Post discussion**.
4. A flagged contribution displays **Spoiler hidden**. Select **Reveal spoiler** to read that contribution. Opening the book again starts with spoilers hidden.
5. To check another reader’s view, switch **Demo reader** to **Bob**. Public reviews and posts remain visible. **My shelves** now shows Bob’s entries. After a refresh, choose your demo reader again to return to that reader’s saved data in the same browser.

## Prototype Overview

Our prototype has four main screens. Readers start in **Discover**, open **Book Details**, and manage their books in **My shelves**. The book page also contains its reviews and discussion. Readers can change their display name and bio in **Profile**. We use browser storage for the demo and an in-memory adapter for testing.

| Component | Responsibility | Example |
|---|---|---|
| Presentation · `src/ui.mjs` | Renders the screens, reads input, and displays acknowledgements and errors. | Shows the last-page prompt and the **Reveal spoiler** control. |
| Application rules · `src/core.mjs` | Validates changes, associates records with a reader/book, and prepares public or private views. | Rejects fractional pages and preserves one primary shelf entry per book and reader. |
| Catalogue and storage · `src/catalogue.mjs`, `src/storage.mjs` | Supplies book fixtures and saves/loads reader records through an adapter. | BrowserStore supports reopening in the same browser. MemoryStore supports isolated checks. |

### Prototype Screenshots

![Discovery screen of the Pages and Prose prototype](evidence/prototype-discover.png)

**Figure 1. Discover.** Search by title or author, then select **View book**. Used in TC-003.

![Book details screen of the Pages and Prose prototype](evidence/prototype-book.png)

**Figure 2. Book Details.** Use this screen to update a shelf, save progress, write a review, or reply to a thread. Used in TC-004 through TC-008.

### Presentation Walkthrough

1. As Guest, search for Austen and open *Pride and Prejudice*.
2. Switch to Alice, add the book to Currently Reading, and save page 216. Open **My shelves** to show 50% progress.
3. Select **Manage book**. Save a 4.25-star review and mark a discussion post as a spoiler.
4. Switch to Bob. Open **My shelves** to show his separate reading list. Return to the book to read Alice’s public review and reveal her post.

## Updated Iteration Plan

Our 2.1 plan put sign-in and access rules first. At the end of 2.2, readers can search, manage a primary shelf, save progress, write a review, and reply to a discussion using demo identities. Account registration is still blocked (TC-001). Our first priority for the next iteration is to run the same reading workflow with two separate accounts and check what each reader can see and change.

### Task Allocation

| Member | Proposed responsibility | How we will check the work |
|---|---|---|
| Jeffray Zhang | Connect shelves and progress to shared storage. Update the test matrix and user manual after integration. | Save a shelf and page number, reopen the app, and check both values. Simulate a failed save and check the error message and last saved page (TC-004, TC-005, TC-010). |
| Liam West | Implement registration, sign-in, and sign-out. Apply ownership checks to profiles, shelves, and reviews. | Use two accounts to check that signing out ends the session, public reviews stay readable, and one reader cannot change another reader’s records (TC-001, applicable steps of TC-026). |
| Muskaan Sengupta | Add optional prose, character, and plot ratings and content warnings. Keep older reviews readable. | Open an older review, edit a new one with optional fields, and check valid and invalid overall ratings (TC-006, TC-015). |
| Tina Kaus | Add custom shelves and organize testing with five first-time readers. | Check that adding a book to a custom shelf preserves its primary status (TC-011). Record how long each reader takes to search, add the book, and change its status (TC-022). |
| Arya Holmukhe | Add page or percentage labels to spoiler posts and check replies after the change. | Flag two posts with different thresholds, reveal one, and check that the other stays hidden. Confirm replies still appear under the correct book (TC-007, TC-008, TC-012). |

### Proposed Timeline

| Time window | Deliverables and checks |
|---|---|
| Week 1 · Nov 30–Dec 6 | Liam sets up two test accounts. Jeffray connects one shelf and progress record to shared storage. Together they check sign-out, reopening, and whether the second reader can access the first reader’s shelf. Muskaan, Tina, and Arya prepare sample reviews, shelves, and posts for their tests. |
| Week 2 · Dec 7–13 | Connect the review fields, custom shelves, and spoiler labels to the prototype. Each feature owner runs the cases listed above and records the actual result. If shared storage is still blocked, record which checks used demo data and leave the two-account checks open. |
| Week 3 · Dec 14–20 | Tina runs the five-reader task. The team fixes issues that prevent a reader from finishing it and repeats the affected tests. Jeffray updates the matrix, manual, and screenshots to match the reviewed build. |

At the end of the iteration, we will demonstrate one reader finding a book, saving progress, and posting a review, then switch accounts to check which records the second reader can access. Any incomplete test will stay open with its owner and the remaining steps. EPUB notes, reading summaries, buddy reads, recommendations, author verification, following, and moderation remain in the backlog for later iterations.

## Code Repository and Submission

| Branch or artifact | Purpose |
|---|---|
| [Team repository](https://github.com/tqeng/pages-prose) | Project code, documentation, and user manual. |
| [ITR2.1](https://github.com/tqeng/pages-prose/releases/tag/ITR2.1) | Release used for the prototype screenshots and test results in this report. |
| ITR2.2 | Submission tag for this report and the accompanying prototype. |
| eClass PDF | Export the requirements, tests, user manual, and prototype overview as one PDF. Check that both screenshots appear before submitting. |
