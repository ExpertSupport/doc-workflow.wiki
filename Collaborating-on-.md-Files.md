

Assume that your peer-B (engineer) has his own fork, branch, and a PR. 

## Scenario 1: Collaborate with an engineer on his branch. 

### Step 1. Add a remote to peer-B's fork.
While adding remotes, give a meaningful name that identifies whose remote you are pointing to. For example, when you are pointing to peer-B's remote, you can give the remote name as "peerBupstream".

### Step 2. Fetch and merge changes from the remote.

In terminal:
```sh
git fetch peerBupstream <peer-B-branchname>
```

### Step 3. Checkout peer-B's working branch.

In terminal:

```sh
git checkout peer-B-branchname
```
Run, 
```git log --oneline``` 

you will see that peer-B's commit is on top of the log.

### Step 4. Make changes to peer-B's .md file and create a commit to track those changes.

 Now, if you do a `git log --oneline` in terminal,  you will see that your commit is on top of the log.

### Step 5. Push the changes back to peer-B's branch.

In terminal:
```sh
git push peerBupstream <peer-B-branchname>
```
*Note that you can only push and submit a PR to their branch. You cannot submit to his PR as we don't have write access to angular/angular*.

### Step 6. Create a PR against peer-B's branch
We cannot push to peer-B's existing PR as we don't have write access to angular/angular. But we can create a PR to their branch. (TODO - How)

### Step 7. peer-B reviews changes to his branch and merges it.

## Scenario 2: Engineer works on writer's branch

### Step 1. Engineer adds a remote to writer's fork.
### Step 2. Engineer fetches the writer's remote branch and makes the necessary edits.
### Step 3. Engineer pushes his changes back to writer's branch.
### Step 4. Writer pulls down the changes made by the engineer to her local.
* In terminal, run:
```sh
     git pull origin <your-branch-name>
```
### Step 5. Writer reviews the changes and creates a PR for the change.
