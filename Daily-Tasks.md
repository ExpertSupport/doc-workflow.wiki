This page lists the daily tasks that you need to perform while contributing to Angular docs.

## Daily Setup

### Step 1: Rebase your branch.

Question JF: What if I'm not yet working in a branch? I'm about to start new work, which will be a new branch. Do we rebase master before creating new branch?

Question JF: Do we do this for every branch we have in action? (assume yes, one by one)

While you are working on a branch over a few days, make sure to Rebase your branch on a regular basis. Rebasing ensures that you have the most recent changes that are in master in your feature branches. You do this because you want your branches to be as close as possible to the master branch with the only differences being your edits. Your branch will have to be up-to-date to merge it with the master branch. 

The commands to rebase are:

* On master: `git pull`. 
* On your branch: `git rebase origin/master`

_Note_: `git pull` _is  two commands&mdash; a fetch and a merge. There may be times when you don't want to merge. In that case, you just do a `git fetch`, a harmless command that goes out and gets the most recent changes to the repo.


#### Conflicts
Sometimes when you rebase, you'll run into conflicts. To fix them, open the file(s) specified in the conflict message in your editor and edit the files so that they include the changes you intend. 

1. Follow steps 5-7 in [this GitHub help doc](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/). 
2. When you've finished editing all the conflicts and saved your file(s), enter this at the command line `git rebase --continue`.

_Note: If you [squash](GitHub-Cookbook#scenario-7-i-want-to-clean-my-commit-history-before-pushing-changes-or-submitting-a-pr-how-do-i-do-that) your commits before rebasing, you may save yourself some work. If you have, for example, 20 commits, they could all potentially cause conflicts when you attempt a merge. Git merges each commit separately, so you could get conflicts over and over as you step through. You'll feel like you're done resolving conflicts only to watch more show up as git applies the next commit. Do yourself a favor in these situations and keep your commits as few in number as possible._
Rebase your branches on a regular basis.

### Step 2: Run yarn

To run `yarn`, open a new terminal and type 
`yarn start`. This turns on the compiler that watches your local folder for changes, translates the markdown to html, and displays the result in your browser. Don't ^C out of this command until you're done for the day. 

Next, open a new tab or window in Terminal and type
`yarn docs-watch`. Again, leave this window open. The watcher is running in the background.

Open a third tab or window in Terminal. Use this screen for git commands as you work.

Note: If you change branches, it's likely that one of the yarn commands will exit. Just restart it. If things still aren't rendering correctly in the browser, exit both of the commands and restart them.

## Daily Work

Question JF: We should add, if new work, create branch. Add link or insert steps here. 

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


Question JF: I recommend breaking this into two activities. 1) Add and commit, which saves your changes to your local/remote git. 2) Push which then pushes up to origin (server). 

Question JF: I recommend in the step 3-4 loop, include the add-commit, as well as "make a file copy to another directory locally just in case git does something odd." Or maybe the extra file system copy goes with the push? 


When you're ready to quit for a while, push your changes up to GitHub. 

1. (Optional but recommended) Check the status of your changes using `git status`.
    
    This will give you a summary of files you've changed, and what state they are in. 

1. Stage your changes using `git add --all`.
    
    This will add the files you have changed to your local repository and stages it for commit.

1. Commit your changes to the local repository using `git commit -m "docs(aio): your-commit-message"`.
    
    This commits all of your changes in the current local branch. 
    
1. Push your changes to GitHub using `git push`.
    
    This pushes your changes to the corresponding branch on GitHub. If that branch doesn't exist on GitHub yet, you need to do `git push --set-upstream origin name-of-your-branch`. The error message will contain the exact syntax for the command just as you should enter it. 

Question JF: Let's be explicit. Git push to where? ExpertSupport/Angular is set as origin? (this will be different if you're doing a different scenario, such as working on an engineer's fork or branch)

