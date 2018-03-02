### Check versions
***

|Git Command|Description |
|:-------|-------:|
| $ git --version| Git version|
|$ yarn -v  | Yarn version|
|$ node -v  | Node version|

### Work with Repositories
***

|Git Command|Description|
|:---------|---------:|
|git clone| Clone a remote repository eg:`git clone https://github.com/your-github-username/angular.git`|
|git remote add [remotename] [url]| Add remore at [url] with the given remote name eg:`git remote add upstream https://github.com/angular/angular.git`|
|git remote -v| Shows the current remote name and the URL to the remote repositories|
|git fetch|Get the latest changes from the origin but not merge|
|git fetch <remote-name> <remote-branch>| Get the latest from a remote branch but not merge|
|git pull| Get the latest changes from the origin and merge them|
|git push| Push changes to remote|
|git push --force-with-lease|Force push without overwriting other's work|

### Work with Branches
***

|Git Command|Description|
|:--------------------------|---------:|
|git branch|List all local branches in the current repository|
|git branch -b <branch-name>| Create a new branch|
|git branch -d <branch-name>| Delete a branch|
|git checkout ````--no-track -b <branch-name> <remote-name>/<remote-branch>````|Create a local branch based on a remote branch|

### Work with Git Staging area 
***

|Git Command|Description|
|:--------------------------|---------:|
|git status| List new or modified files not yet committed|
|git add [file]| Add current file to the next commit|
|git add --all| Add all current changes to the next commit|
|git commit -m "docs: descriptive message"|Commit all changes in the tracked files|
|git rm --cached [file]|Unstage the file (new file), but preserve the contents|
|git reset [file]|Unstage the file (an already existing file), but preserve the contents|

### Inspect
***

|Git Command|Description|
|:----------|-----------:|
|git log| Show full change history|
|git log --oneline| Show change history in an alternative format|

### Rewrite History
***

|Git Command|Description|
|:--------|-----------:|
|git rebase|Integrating changes from one branch onto another|
|git merge| Integrating changes from one branch onto another -results in merge commits|
|git rebase -i HEAD~N|Squash the last N commits|
|git rebase -abort|Abort a rebase|
|git rebase -continue|Continue a rebase after resolving conflicts
|git commit --amend|Modify the most recent commit. Lets you combine staged changes with the previous commit instead of creating an entirely new commit. |


### Undo Changes
***

|Git Command|Description|
|:-------|---------:|
|git revert [commit]|Revert a commit |
|git reset [commit]| Reset your current branch to a previous commit]
|git checkout HEAD [file]|Discard local changes to a specific file|
|git checkout -- filename |Assuming you did not commit the file, or add it to the index|
|git reset HEAD filename, git checkout -- filename|Assuming you added it to the index, but did not commit it|
|git checkout origin/master filename|Assuming you did commit it|





