
To clean your commit history when you are done with your changes, squash them to a single commit.

To squash the last N commits into one, do the following:

### Step 1. Run the rebase command.

```sh
git rebase -i HEAD~N
```
This will open up a text editor with a file that lists all the commits in your branch. 

![squash-list](https://github.com/ExpertSupport/doc-workflow/blob/master/img/squash1.png)

> Relavent git commands
> - [git-rebase](https://git-scm.com/docs/git-rebase)

### Step 2. From the list of commits displayed, for every line except the first, replace the word ```pick``` with the word ```fixup``` (f). It will end up looking like this:

![fix](https://github.com/ExpertSupport/doc-workflow/blob/master/img/nano2.png)

 ### Step 3. Save and quit the editor. 

 4. Push your changes to remote.

When you perform a rebase or amend a commit, git history changes on your local and you need to force push to your remote branch.

```sh
$ git push origin branch-name --force-with-lease
```

**Note**: When you squash commits, the new commit uses the datestamp of the oldest commit. This is expected, but it can be confusing if you make changes and squash on March 18, 2018 and have the final commit appear as February 1, 2018. 


> Relavent git commands
> - [git-push](https://git-scm.com/docs/git-push)