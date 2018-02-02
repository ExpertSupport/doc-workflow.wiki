|Check Versions|Description|
|:---------|---------:|
|git --version|Get the version of Git|
|yarn -v |Get the version of Yarn|
|node -v|Get the version of Node|

|Work with Repositories|Description|
|:---------|---------:|
|git clone https://github.com/your-github-username/angular.git| Clone your angular fork to local|
|git remote add upstream https://github.com/angular/angular.git| Add upstream to angular/angular repo|
|git remote -v| View the current remotes|

|Work with Branches|Description|
|:---------|---------:|
|git branch|List all local branches in the current repository|
|git branch -b <branch-name>| Create a new branch|
|git branch -d <branch-name>| Delete a branch|
|git checkout --no-track -b <branch-name> <remote-name>/<remote-branch>|Create a local branch based on a remote branch|