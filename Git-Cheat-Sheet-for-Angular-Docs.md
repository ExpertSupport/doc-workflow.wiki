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
|`git clone https://github.com/your-github-username/angular.git`| Clone your angular fork to local|
|`git remote add upstream https://github.com/angular/angular.git`| Add upstream to angular/angular repo|
|git remote -v| Shows the current remote name and the URL to the remote repositories|
|git fetch|Get the latest changes from the origin but not merge|
|git fetch <remote-name> <remote-branch>| Get the latest from a remote branch but not merge|
|git pull| Get the latest changes from the origin and merge them|

### Work with Branches
***

|Git Command|Description|
|:--------------------------|---------:|
|git branch|List all local branches in the current repository|
|git branch -b <branch-name>| Create a new branch|
|git branch -d <branch-name>| Delete a branch|
|git checkout --no-track -b <branch-name> <remote-name>/<remote-branch>|Create a local branch based on a remote branch|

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
|git rebase| |
|git rebase -abort|Abort a rebase|
|git rebase -continue|Continue a rebase after resolving conflicts
|git commit --amend| |

### Undo Changes
***

|Git Command|Description|
|:-------|---------:|
|git revert[commit]