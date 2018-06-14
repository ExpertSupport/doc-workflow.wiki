Once the contents are published on Angular docs website:

### Step 1. Go to the [Angular docs web site](https://angular.io/docs) and make sure correct content is published under correct releases. For most changes, this will be both next and stable (PR target was master-and-patch). For changes that are for a future release, this is probably just next (PR target was master). 
### Step 2. Check that PR is closed.
### Step 3. If there's a related issue, check that it is closed.
### Step 4. Clean up and remove merged branches

When you are finished with your changes, and your changes have been merged back into the main repo, you need to delete your branch in two places: locally and on GitHub.

#### Delete a branch locally
When your work is merged into master, you can delete your local branch with the following command:

`git branch -D your-branch-name`

#### Delete a branch on GitHub
You can delete your remote branch in several different ways. The easiest is to go to the GitHub page of the repo your branch is in, go to the branches tab, and then click on the red trash can for the branch you want to delete. 

*Note*: If you're interested in the command line methods, see [this Stack Overflow question](https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely).

> Relavent git commands
> - [git-branch](https://git-scm.com/docs/git-branch)