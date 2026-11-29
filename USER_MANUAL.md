# Pages & Prose User Manual

## Start the prototype

1. Open the Team 8 repository and select the **ITR2.2** tag to use the version described here. Download or clone it and open a terminal in the folder containing `package.json`.
2. With Node.js 22 or later installed, run `npm start`. Open <http://127.0.0.1:3000> in your browser.
3. Leave **Demo reader** on **Guest** to browse. Choose **Alice** or **Bob** to save changes. Use sample information. These identities share storage in the same browser.

## Find a book and track your reading

1. In **Discover**, enter `Austen` under **Search by title or author** and select **Search**. Choose **View book** on *Pride and Prejudice*. A search with no matches displays a message. Clear the field and search again to see the full catalogue.
2. Choose **Alice**, set **Reading status** to **Currently Reading**, and select **Add to shelf**. Enter `216` under **Current page** and select **Save progress**. The book shows **50% complete**.
3. Open **My shelves** to check the saved page. Choose **Manage book** to continue. At page 432, save progress, choose **Completed**, and select **Update shelf** to record the completion date. Changing back to **Currently Reading** clears the date.
4. Choose **Remove from shelves** to remove the entry. For a book with an unknown total, such as *Unknown Pages*, page entry is disabled. For a known total, enter a whole number between zero and the last page.

## Write a review, edit your profile, and discuss a book

1. On the book page, find **Community reviews**. Enter a rating such as `4.25`, write your review, and select **Save review**. Edit the same form to revise your review or use **Delete my review** to remove it.
2. Open **Profile**, edit **Display name** and **About you**, and select **Save profile**. Your saved reviews appear below. Select a book title there to return to its page.
3. Under **Book discussion**, leave **Reply to** on **New thread** to start a conversation, or choose an existing thread to reply. Enter **Discussion text**, select **Contains spoilers** if appropriate, and choose **Post discussion**.
4. A flagged contribution displays **Spoiler hidden**. Select **Reveal spoiler** to read that contribution. Opening the book again starts with spoilers hidden.
5. To check another reader’s view, switch **Demo reader** to **Bob**. Public reviews and posts remain visible. **My shelves** now shows Bob’s entries. After a refresh, choose your demo reader again to return to that reader’s saved data in the same browser.
