# **Pull Request Cheat-sheet**
Thank you Ritesh!

## **Reviewing a PR:**

1. On the main repo, go to **Pull requests** and select the PR that you want to review.

2. Go to **Files changed** section of the PR to see all the changes that the contributor wants to merge.

3. While going over the code for review, if you want to add a comment on a specific line(feedback to contributor), you can do that by clicking on **blue +** button on line number of code(shows up on hovering on code). Click and drag to select multiple lines.
[https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request)

4. Once done, click on **Review changes**, Type a comment summarizing your feedback on the proposed changes. 
   One of 3 options can be done: 
   * Select **Comment** to leave general feedback without explicitly approving the changes or requesting additional changes.
   * Select **Approve** to submit your feedback and approve merging the changes proposed in the pull request. 
   [https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/approving-a-pull-request-with-required-reviews] 
   (https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/approving-a-pull-request-with-required-reviews)
   * Select **Request changes** to submit feedback that must be addressed before the pull request can be merged. (line comments shows where changes might be necessary)

5. Finally, click on **submit review**.
 
## **Running PR changes locally:**

You might want to get the changes in the PR to run locally, to check for merge conflicts, and additional changes you might want to add before approving and merging in Github.

To get PR change to run locally-
1. Make sure working tree is clean

2. Fetch the pull request from the Github
**git fetch origin pull/<pull request number (shown next to title on Github>/head && git checkout FETCH_HEAD**

If you are running from your own fork, if you have set up the Code for Chicago repo as your remote upstream repo, use the following command:
**git fetch upstream pull/<pull request number (shown next to title on Github>/head:<Your new branch name>**
then **git checkout <Your new branch name (that you just created)>**

3. You can run and make changes as you want locally now

4. After playing with the PR, if you want to add your changes to existing PR:
   * Add changes: **git add <changed files>**
   * Commit Changes: **git commit -m ‘commit message’**
   * Push to the github repo: **git push origin <branchName>**
 
## Merging a PR:
Unless there is a merge conflict, a PR is finally merged into the base branch.
[https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request)
1. Go to the **Pull Requests** and select the PR to merge.
 
2. If all commits in PR are to be merged into base branch, click on **Merge pull request**. All commits in PR can be squashed into 1 commit for cleaner logs, click on **down arrow beside Merge pull request** and click on **Squash and merge**
 
3. If prompted, type a commit message/ accept default message
 
4. Choose **git author email address** from email address drop down menu, below commit message field.
 
5. **Confirm merge, Confirm squash merge**

## Closing a PR without Merge:
If PR is not required anymore, it can be closed without merging. Goto the PR to close and click on **Close pull request** at the bottom of PR, below comment box.
[https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/closing-a-pull-request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/closing-a-pull-request)
  
## Note: 
After making a PR, please leave a message in the Slack **gcfd-frontend** channel specifying someone to review the PR. A review will be submitted in around 4 days (may take longer).