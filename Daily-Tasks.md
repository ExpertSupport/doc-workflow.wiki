This page lists the daily tasks that you need to perform while contributing to Angular docs.

The document assumes that:
* You are working in a local branch.
* You have `yarn` running.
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

### Step 1 - Open VSC with files you want to work on

Quick version: In a Terminal window, `cd` to the directory you are working in, enter the command `code .` 
This opens all of the files in that directory.

Longer version: Open VSC from the Finder, navigate to the right folder, and open the files/folders you want. 

### Step 2 - Edit files

You can create new files, edit files, delete files, etc. Save them as you work.

### Step 3 - Review your work

1. Open browser (Chrome works best.)
1. Go to `localhost:4200`.

### Step 4 - Repeat Steps 3 & 4 as many times as necessary.

### <a id='push'>Step 5 - Push your work up to GitHub </a>

When you're ready to quit for a while, push your changes up to GitHub. 

1. (Optional but recommended) Check the status of your changes using `git status`.
    
    This will give you a summary of files you've changed, and what state they are in. 

1. Stage your changes using `git add --all`.
    
    This will add the files you have changed to your local repository and stages it for commit.

1. Commit your changes to the local repository using `git commit -m "docs(aio): your-commit-message"`.
    
    This commits all of your changes in the current local branch. 
    
1. Push your changes to GitHub using `git push`.
    
    This pushes your changes to the corresponding branch on GitHub. If that branch doesn't exist on GitHub yet, you need to do `git push --set-upstream origin name-of-your-branch`. The error message will contain the exact syntax for the command just as you should enter it. 