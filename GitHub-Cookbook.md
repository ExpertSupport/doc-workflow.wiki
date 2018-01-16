This page provides instructions on how to perform the basic GitHub scenarios you will find while contributing to Angular docs.

The lesson assumes that you have already cloned [ExpertSupport/angular](https://github.com/ExpertSupport/angular) to your local.

## Scenario 1. What is my Git workflow when I am working alone on documentation?

### Step 1: Create a feature branch

* In Terminal:

``` sh 
$ git checkout -b name-of-your-new-branch
```

### Step 2: Perform your [daily tasks](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Tasks).

### Step 3 (Optional): Perform a [daily shutdown](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Shut-Down) routine.

## Scenario 2: How do I get my work reviewed by engineers via github?

To get your work reviewed by engineers, you need to [push](Daily-Tasks#step-5---push-your-work-up-to-github-) your changes to `ExpertSupport/angular` and then create a PR to the angular/angular repo and tag all reviewers. 

![submit-pr](https://github.com/ExpertSupport/doc-workflow/blob/master/img/submits-pr.jpg)

Follow these steps to create a PR:
1. Go to your repo on GitHub.
1. Click the `New Pull Request` button. There are several routes to creating a PR. This button is one. Another is in the branches tab where there is a `New Pull Request` button. If you've just pushed up, you might also see a green `New Pull Request` button. Any of these will take you to the same place. 
1. For Angular, you will need to fill out the automatically generated form in the PR comments section. Fill everything out to the best of your ability. PR should have [WIP] prefix in title/description as shown below:
![WIP-title](https://github.com/ExpertSupport/doc-workflow/blob/master/img/wip-img.png)
1. click “Create pull request”. 
1. To let the appropriate person or people know about your PR, you can tag them in the PR as well as let them know on slack.

## Scenario 3: How do I process comments in a PR?

### Step 1: Project owner provides review in PR

After you create a PR with your changes, the project owner can review the files changed and comment on specific sections of a file on a pull request's `Files changed` tab. Once he/she makes this comment, the person who opened the Pull Request (and anyone else watching the repository) will get a notification.

### Step 2: View all of the reviews a pull request has received in the `Conversation timeline`. 
### Step 3: Update your files with the requested changes.
### Step 4: Leave a comment to acknowledge that you have addressed the comment.
To reply to an existing line comment, you'll need to navigate to the comment on either the `Conversation` tab or `Files changed` tab and add an additional comment below it.

Adding commits to an existing Pull Request doesn’t trigger a notification, so leave a comment to inform the project owner that you have made the requested change. Once you make changes based on the review comments, you can also see that the old code comment has been collapsed in the updated Pull Request, since it was made on a line that has since been changed. 



## Scenario 4: After I incorporate review feedback, what should I do for my updates to show in an existing PR?

If you have an existing PR, after you commit and [push](Daily-Tasks#step-5---push-your-work-up-to-github-) changes to ExpertSupport/angular the related PR gets updated automatically.
![comments](https://github.com/ExpertSupport/doc-workflow/blob/master/img/pr-comments.jpg)

## Scenario 5: What is my workflow when I am assigned an open issue?

### Step 1: Follow steps in [Scenario 1](#scenario-1-what-is-my-git-workflow-when-i-am-working-alone-on-documentation), [Scenario 2](#scenario-2-how-do-i-get-my-work-reviewed-by-engineers-via-github), and [Scenario 3](#scenario-3-after-i-incorporate-review-feedback-what-should-i-do-for-my-updates-to-show-in-an-existing-pr). 

### Step 2: Check your PR to make sure that both [Travis CLI](https://travis-ci.org/) build and [Mary Poppins](https://github.com/mary-poppins/mary-poppins) was run successfully.

You will see the following in your PR if Mary Poppins was successful:
![mar-poppins](https://github.com/ExpertSupport/doc-workflow/blob/master/img/mary-poppins.png)

There will often be several rounds of feedback and fixes. After you have addressed all the review feedback, the reviewer needs to approve your changes. You aren't done until all the reviewers listed in the PR have approved your pull request.  

Finally, your PR will be accepted and your changes will be merged to the main repo. 

JF: Let's make step 3 a new page with the title "Cleaning up at the end of a project" 
Other steps in that:
- make sure correct content is published on Angular docs web site under current release
- make sure PR is closed
- If there's a related issue, make sure that is closed
- and now clean up you files and branches.....

### Step 3: Clean up and remove merged branches
When you are finished with your changes, and your changes have been merged back into the main repo, you need to delete your branch in two places: locally and on GitHub.

#### Delete a branch locally
When your work is merged into master, you can delete your local branch with the following command:

`git branch -D your-branch-name`

#### Delete a branch on GitHub
You can delete your remote branch in several different ways. The easiest is to go to the GitHub page of the repo your branch is in, go to the branches tab, and then click on the red trash can for the branch you want to delete. 

![delete-merged-branch](https://github.com/ExpertSupport/doc-workflow/blob/master/img/delete-merged-branches.jpg)

*Note*: If you're interested in the command line methods, see [this Stack Overflow question](https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely).

## Scenario 6: A Writer asked me to review his/her work, which he/she has pushed to ExpertSupport/angular. How do I collaborate with another writer on the same .md file?

### Step 1. *Clone* ExpertSupport/angular to your local.
 
 This will also add a Git remote called origin to ExpertSupport/angular.

### Step 2. Fetch and merge changes from the remote.

In terminal:
```sh
git pull origin master
```

### Step 3. Checkout your peer's working branch.

In terminal:

```sh
git checkout their-branchname
```

### Step 4. Perform a git rebase to ensure that the current checked out branch is up to date with the origin master.

In terminal:
```sh
git rebase origin/master
```

### Step 5. Copy edit his/her work and create a commit to track those changes.

### Step 6. Push the changes back to remote.

In terminal:
```sh
git push origin their-branch name
```
_Note_: Before pushing your changes back to your peer's branch, check with him/her to make sure that they are okay with it.

# Scenario 7: How do I copy edit an engineer's work

### Step1. Clone his/her forked repo.
 
 Clone their forked repo of angular/angular to your local. This will also add a Git remote called _origin_ that points back to the forked repository.

![fork](https://github.com/ExpertSupport/doc-workflow/blob/master/img/remote-fork.png)
### Step 2. Fetch and merge changes from the remote.

In terminal:
```sh
git pull origin master
```

### Step 3. Checkout his/her working branch.

In terminal:

```sh
git checkout their-branchname
```

### Step 4. Perform a git rebase 

This ensures that the current checked out branch is upto date with the orgin master

In terminal:
```sh
git rebase origin/master
```
### Step 5. Copy edit his work and create a commit to track those changes.

### Step 6. Push the changes back to remote.

In terminal:
```sh
git push origin their-branch name
```

**Note:** if you have write access to engineer's fork, push your change to their fork. Otherwise push to ExpertSupport/angular and submit a PR to engineer's repo.

## Scenario 8: I want to clean my commit history before pushing changes or submitting a PR. How do I do that?</a>

To clean your commit history when you are done with your changes, squash them to a single commit.

To squash the last N commits into one, do the following:

### Step 1. Run the rebase command.

```sh
git rebase -i HEAD~N
```
This will open up a text editor with a file that lists all the commits in your branch. 

![squash-list](https://github.com/ExpertSupport/doc-workflow/blob/master/img/squash1.png)

### Step 2. From the list of commits displayed, for every line except the first, replace the word ```pick``` with the word ```fixup``` (f). It will end up looking like this:

![fix](https://github.com/ExpertSupport/doc-workflow/blob/master/img/nano2.png)

 ### Step 3. Save and quit the editor. 

 4. Push your changes to remote.

**Note**: If you've already pushed commits to GitHub, and then squash them locally, you will have to force the push to your branch.

```sh
$ git push origin branch-name --force
```
