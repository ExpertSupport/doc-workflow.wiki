After new or updated doc has been released, it's good housekeeping to clean up. 

### Step 1. Check that your PR is merged and closed

Look at your PR in GitHub.

* Verify that your PR contains an indication that your content was merged. 
* Verify that the PR is closed.

If caretaker has not done both of those steps, then review the Conversation thread to ensure that all checks are passing and that there are no new comments or requests from reviewers or caretaker. Ensure your PR has the label `PR: merge`. If all of that is good and it's been less than a week, then check back tomorrow. If it seems stuck, contact Jennifer. 


### Step 2. Make sure correct content is published under correct releases

1. Go to the [Angular docs web site](https://angular.io/docs). 
1. Verify that you changes appear in the correct published releases. Most changes should be in both stable and next. 

| Compatibility                  | PR target        | Published release |
| ------------------------------ | ---------------- | ----------------- |
| Current and future releases    | master-and-patch | stable and next   |
| Future releases only 
  (Beta, RC, next major release) | master-only      | next              |
| Current release only (rare)    | patch-only       | stable            |

### Step 3. If there's a related issue, check that it is closed.

Look at your PR in GitHub. 

If the commit that was merged has a message that included the correct "closes" clause, then the related issue should have been closed automatically when the commit was merged (and the PR was closed). 

If not, you have to close the issue manually. The PR should contain the related issue number. Go back to that issue, *ensure that all problems have been resolved*, make a note about which PR resolved the issue, and then close it. 

### Step 4. Clean up and remove merged branches

When you are finished with your changes, and your changes have been merged back into the main repo, you can safely delete your branch in two places: locally and on GitHub.

#### Delete a branch locally
When your work is merged into master, you can delete your local branch with the following command:

`git branch -D your-branch-name`

#### Delete a branch on GitHub
You can delete your remote branch in several different ways. The easiest is to go to the GitHub page of the repo your branch is in, go to the branches tab, and then click on the red trash can for the branch you want to delete. 

*Note*: If you're interested in the command line methods, see [this Stack Overflow question](https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely).

> Relavent git commands
> - [git-branch](https://git-scm.com/docs/git-branch)