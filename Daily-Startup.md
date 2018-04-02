
This page lists the daily setup that you need to perform while contributing to Angular docs.

### Step 1. Maintain your angular/angular fork

Follow the steps in [Maintain your Fork](Maintain-a-Fork) wiki to keep your fork up-to-date with the upstream.

```
git checkout master
git pull upstream master
git push origin master
```

### Step 2: Rebase all of your active branches

Do this for every branch that has work in progress. 
If you are starting a new project, skip to [Step 3](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Startup#step-3-run-yarn).

1. Switch to your branch: `git checkout branchname`.
2. On your branch, rebase: `git rebase origin/master`

While you are working on a branch over a few days, make sure to Rebase your branch on a regular basis. Rebasing ensures that you have the most recent changes that are in master in your feature branches. You do this because you want your branches to be as close as possible to the master branch with the only differences being your edits. Your branch will have to be up-to-date to merge it with the master branch. 

_Note_: `git pull` _is  two commands&mdash; a fetch and a merge. There may be times when you don't want to merge. In that case, you just do a `git fetch`, a harmless command that goes out and gets the most recent changes to the repo.

JF: This reference to git pull makes no sense. The instructions did not have us just do a git pull. I am getting an message onscreen that recommends git pull, so maybe the doc is just incomplete here. It should explain when git recommends a git pull, whether or not to do it, and if so exactly how to do it. 

#### Conflicts
Sometimes when you rebase, you'll run into conflicts. To fix them, open the file(s) specified in the conflict message in your editor and edit the files so that they include the changes you intend. 

1. Follow steps 5-7 in [this GitHub help doc](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/). 
2. When you've finished editing all the conflicts and saved your file(s), enter this at the command line `git rebase --continue`.

_Note: If you [squash](GitHub-Cookbook#scenario-7-i-want-to-clean-my-commit-history-before-pushing-changes-or-submitting-a-pr-how-do-i-do-that) your commits before rebasing, you may save yourself some work. If you have, for example, 20 commits, they could all potentially cause conflicts when you attempt a merge. Git merges each commit separately, so you could get conflicts over and over as you step through. You'll feel like you're done resolving conflicts only to watch more show up as git applies the next commit. Do yourself a favor in these situations and keep your commits as few in number as possible._
Rebase your branches on a regular basis.

> Relavent git commands
> - [git-rebase](https://git-scm.com/docs/git-rebase)


#### Troubleshooting Rebase

Sometimes after you rebase your local branch with master ([Step 2](#rebase-all-of-your-active-branches)), you will get the following Git error:
```
Your branch and 'origin/branch_xxx' have diverged, and have 3 and 1 different commit(s) each, respectively.
```
This happens if you rebase your local branch which was previously pushed to the origin repository. Since Rebase changes history, you have different local and remote origin state as shown below:

![rebase-history](https://github.com/ExpertSupport/doc-workflow/blob/master/img/rebase-history.jpg)

If this is your case, and you know you are the only one working on the branch, you can force Git to push your changes to `origin/branch_xxx`:

JFELL: DO NOT DO THIS! If you do this, those other commits are pulled into your PR. Those other commits are likely unrelated to your work, so DO NOT DO THIS!!!!! If you do this and get other commits pulled into your PR, see Troubleshooting commits to fix: https://github.com/ExpertSupport/doc-workflow/wiki/Toubleshooting-commits

```$ git push origin branch_xxx --force-with-lease```



### Step 3: Run yarn

Open a new terminal, cd to the `angular/aio` directory, and type `yarn start`. 
This starts the script specified in `package.json`, which calls other scripts/programs.
Next, open a new tab or window in Terminal and type
`yarn docs-watch`.
This turns on the compiler that watches your local folder for changes, translates the markdown to html, and displays the result in your browser. Don't ^C out of this command until you're done for the day. 

*NOTE:* To do these two steps at once in a single terminal window, run: `yarn serve-and-sync` 
This doesn't always work, especially on Windows, but when it does it is more convenient to have just the one terminal running yarn.

Open a third tab or window in Terminal. Use this screen for git commands as you work.

Note: If you change branches, it's likely that one of the yarn commands will exit. Just restart it. If things still aren't rendering correctly in the browser, exit both of the commands and restart them.

