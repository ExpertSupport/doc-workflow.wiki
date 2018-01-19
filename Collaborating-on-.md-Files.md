Follow the steps below to collaborate on the same .md file with another writer.
The lesson assumes that you have already cloned [ExpertSupport/angular](https://github.com/ExpertSupport/angular).

Also assume that your peer is Writer B.

### Step 1. Fetch and merge changes from the remote.

In terminal:
```sh
git pull origin master
```
To ensure that you have the recent update to the remote-tracking branches, do a `git fetch`.

```sh
git fetch
```

### Step 2. Checkout Writer B's working branch.

In terminal:

```sh
git checkout writer-B-branchname
```
### Step 4: In terminal:
```git log --oneline``` 

you will see that Writer B's commit is on top of the log.

### Step 5. Make changes to Writer B's .md file and create a commit to track those changes.

 Now, if you do a `git log --oneline` in terminal,  you will see that your commit is on top of the log.

### Step 6. Push the changes back to remote.

In terminal:
```sh
git push origin writer-B-branchname
```
_Note_: Before pushing your changes back to your peer's branch, check with him/her to make sure that they are okay with it.

Now if writer B wants to make changes to the same .md file, follow the steps below:

### Step 1 : In Writer B's terminal:

```sh
git log --oneline
```
to verify that Writer B's commit is on top of the log.

### Step 2: In Writer B's terminal:
```git remote -v```
to see Writer B's remote repositories.

### Step 3: In Writer B's terminal:
```sh
git pull origin writer-B-branchname
```

Now, if Writer B's does a `git log --oneline`, he/she will see that your changes are on top of the log.

### Step 4: Now Writer B can open an editor and continue editing his/her files.