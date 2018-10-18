After new or updated doc has been **_released,_** it's good housekeeping to clean up. 

### Step 1. Check that your PR is merged and closed.

Look at your PR in GitHub and verify two things: 

* Verify that your PR contains an indication that your content was merged. 
* Verify that the PR is closed.

If caretaker has not done both of those steps, then review the Conversation thread to ensure that all checks are passing and that there are no new comments or requests from reviewers or caretaker. Ensure your PR has the label `PR: merge`. If all of that is good and it's been less than a week, then check back tomorrow. If it seems stuck, contact Jennifer. 

To double-check that your content has been merged, pull down and check out master (just as you do at the start of your day) and then either:

* Open the source markdown file and ensure your changes are present.
* Review the local preview in your browser.


### Step 2. Check that the correct content is published.

1. Open a new browser window or tab. _Do not trust a window or tab that may have cached the Angular docs._
1. Go to the [Angular docs web site](https://angular.io/docs). 
1. Verify that you changes appear in the correct published releases and *only* in those releases. Most changes should be in both stable and next. See [Doc PR targets and releases](https://github.com/ExpertSupport/doc-workflow/wiki/Doc-PR-targets-and-releases) for more information.


### Step 3. If there's a related issue, check that it is closed.

Look at your PR in GitHub. 

If the commit that was merged has a message that included the correct "closes" clause, then the related issue should have been closed automatically when the commit was merged (and the PR was closed). 

If not, you have to close the issue manually. The PR should contain the related issue number. Go back to that issue, *ensure that all problems have been resolved*, make a note about which PR resolved the issue, and then close it. 


### Step 4. Clean up and remove merged branches

To ensure that you don't lose any work, "measure twice, cut once." 

1. Repeat step 1 above to verify that your content has been merged.
1. Repeat step 2 above to verify that your content has been published.

_**Warning: Only after the PR is merged and the right content is published, then you may safely delete your branches.**_

To finish cleaning up your work, you delete your branch in two places: locally and on GitHub.

#### Delete a branch locally
To delete your local branch use the following command:

`git branch -D your-branch-name`

#### Delete a branch on GitHub
You can delete your remote branch in several different ways. The easiest is to go to the GitHub page of the repo that your branch is in, go to the branches tab, and then click on the red trash can for the branch you want to delete. 

*Note*: If you're interested in the command line methods, see [this Stack Overflow question](https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely).

> Relavent git commands
> - [git-branch](https://git-scm.com/docs/git-branch)