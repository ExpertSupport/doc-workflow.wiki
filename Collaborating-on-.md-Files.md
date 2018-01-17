Follow the steps below to collaborate on the same .md file with another writer.
The lesson assumes that you have already cloned [ExpertSupport/angular](https://github.com/ExpertSupport/angular).

### Step 1. Fetch and merge changes from the remote.

In terminal:
```sh
git pull origin master
```

### Step 2. Checkout your peer's working branch.

In terminal:

```sh
git checkout their-branchname
```

### Step 3. Perform a git rebase to ensure that the current checked out branch is up to date with the origin master.

In terminal:
```sh
git rebase origin/master
```

### Step 4. Copy edit his/her work and create a commit to track those changes.

### Step 5. Push the changes back to remote.

In terminal:
```sh
git push origin their-branch name
```
_Note_: Before pushing your changes back to your peer's branch, check with him/her to make sure that they are okay with it.