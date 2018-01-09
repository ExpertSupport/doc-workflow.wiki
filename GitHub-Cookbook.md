This page provides instructions on how to perform the basic GitHub scenarios you will find while contributing to Angular docs.

## Scenario 1. What is my Git workflow when I am working alone on documentation?

### Step 1: Clone the repo you want to make contributions to.
In Terminal:
```sh
$ git clone the-angular-repo-you-want-to-clone
```

### Step 2: Create a feature branch

* In Terminal:

``` sh 
$ git checkout -b name-of-your-new-branch
```

### Step 3: Pull latest changes from the origin to your local

```sh
$ git pull origin master
```

### Step 4: Perform your [daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Tasks).

### Step 5: Rebase your branch.

Rebasing makes sure that you have the most recent changes that are in master in your feature branches. You do this because you want your branches to be as close as possible to the master branch with the only differences being your edits. Your branch will have to be up-to-date to merge it with the master branch. If it isn't, the owner of the repo will ask you to rebase. If you've been rebasing all along, it should be an easy task. If you haven't, it will be more involved.

The commands to rebase are:

* On master: `git pull`. 
* On your branch: `git rebase origin/master`

_Note_: `git pull` _is  two commands&mdash;a fetch and a merge. There may be times when you don't want to merge. In that case, you just do a `git fetch`, a harmless command that goes out and gets the most recent changes to the repo. You won't need to apply this knowledge right away, but the longer you work on the docs, more likely the occasion is to arise. So keep this note in the back of your mind._


#### Conflicts
Sometimes when you rebase, you'll run into conflicts. To fix them, open the file(s) specified in the conflict message in your editor and edit the files so that they include the changes you intend. 

1. Follow steps 5-7 in [this GitHub help doc](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/). 
2. When you've finished editing all the conflicts and saved your file(s), enter this at the command line `git rebase --continue`.

_Note: If you squash your commits before rebasing, you may save yourself some work. If you have, for example, 20 commits, they could all potentially cause conflicts when you attempt a merge. Git merges each commit separately, so you could get conflicts over and over as you step through. You'll feel like you're done resolving conflicts only to watch more show up as git applies the next commit. Do yourself a favor in these situations and keep your commits as few in number as possible._

### Step 6: Push back the latest commits from rebase.

Do a push --force after rebasing

```sh
$ git push --force
```