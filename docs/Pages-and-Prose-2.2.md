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
