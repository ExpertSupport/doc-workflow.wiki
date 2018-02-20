
# Scenario 1: Collaborate with a peer on their branch.
Assume that a peer (e.g. `peerB`) has his own fork, branch, and a pull request against
`angular/angular`. That peer could be an author, an engineer, or any contributor from the community.


## Step 1. Add a peer's fork as a remote.
If you haven't already added their fork as a remote (i.e. you haven't worked with them on a pull
request before), you need to add it now. This is not strictly necessary, but makes things easier
(e.g. less typing, better overview, etc).

While adding remotes, give a meaningful name that identifies whose fork you are pointing to. For
example, use the peer's username. The command for adding a new remote is:

```
git remote add <alias> <fork-url>
```

The URLs of forks of `angular/angular` on GitHub have the form
`https://github.com/<peer-username>/angular.git`. For example, to add `peerB`'s fork as a remote run:

```
git remote add peerB https://github.com/peerB/angular.git
```

> Relevant git commands:
> - [git-remote](https://git-scm.com/docs/git-remote)


## Step 2. Fetch a branch from a peer's fork.

Once you have added a peer's fork as a remote, you can `clone` one of their branches locally by
running the following commands:

```
# Fetch a branch:
git fetch peerB <branch-name>

# Create a local branch (i.e. a branch on your local clone) based on the peer's branch:
git checkout --no-track -b <branch-name> peerB/<branch-name>
```

Once you have a local copy of the branch, you want to push that to _your_ fork (so that your fork
and your local clone are in sync). Later, you will use the branch on your fork to create a pull
request against the peer's branch.

```
# Push the local branch to your fork:
git push -u origin <branch-name>
```

> Relevant git commands:
> - [git-checkout](https://git-scm.com/docs/git-checkout)
> - [git-fetch](https://git-scm.com/docs/git-fetch)
> - [git-push](https://git-scm.com/docs/git-push)


## Step 3. Inspect the peer's branch
You are now on your local copy of the peer's branch. You can now inspect the commits on the branch
with git commands like `log`, `diff`, `show`, etc. For example, to see a summary of the last 10
commits on the branch run:

```
git log --oneline -10
```

> Relevant git commands:
> - [git-diff](https://git-scm.com/docs/git-diff)
> - [git-log](https://git-scm.com/docs/git-log)
> - [git-show](https://git-scm.com/docs/git-show)


## Step 4. Make and commit changes to `.md` files.
While you are on your local branch copy, make changes to `.md` files as usual. Once you are done
with a set of changes, commit them to your local branch (e.g. with
`git commit -a -m "<commit-message>"`).

When you are done with all the changes, you need to update the remote branch on _your_ fork. In
order to do that, you need to push the changes to your branch:

```
git push
```

> Relevant git commands:
> - [git-commit](https://git-scm.com/docs/git-commit)
> - [git-push](https://git-scm.com/docs/git-push)


## Step 5. Create a pull request against a peer's branch.
Since you do not have the rights to update the peer's branch on their fork directly, you will submit
a pull request against their fork/branch. The peer can then review the changes and merge the pull
request, thus updating their branch with your changes.

There are several ways to create a [pull request](https://github.com/ExpertSupport/doc-workflow/wiki/Starting-a-New-Project#step-4-create-a-pr-and-link-it-with-the-issue-number).
Just make sure that you choose your peer's fork and branch as "target" and the branch on _your_ fork as
the "source".

**Note:**
If the peer has opened a pull request against `angular/angular` from their branch, then merging your
changes into their branch (via your pull request) will automatically propagate the changes to their
pull request.


## Step 6. Updating your local branch from a remote branch.
There are two cases:

### A. You merged a pull request from a peer into _your_ remote branch.
In that case, the remote branch that is on your fork will have changes that are not yet incorporated
into the local copy of your branch. In order to bring your local branch up-to-date with the remote
branch, you need to "pull" the changes:

```
# First switch to the local branch you want to update:
git checkout <branch-name>

# Then the changes from the remote branch (on your fork):
git pull
```

**Note:**
The syntax for pulling from a remote branch is `git pull <remote-alias> <branch-name>`, but usually
your local branches are set to track your fork's remote branches, which means that you can use the
shorter form `git pull` to pull from _your_ fork.

### B. A peer has pushed more changes to their remote branch after you "cloned" it.
Imagine the following scenario:

You "cloned" a branch from a peer's fork, made some changes, then commited and pushed to your fork
and finally created a pull request (as described in steps 1-5). The peer merged your pull request
into their remote branch, at which point the remote branch on the peer's fork, the remote branch on
your fork and your local branch are all in sync. Later, the peer pushed more changes to their remote
branch and now you want to add yet more changes yourself.

Since your remote and local branches are not any more up-to-date with your peer's remote branch, you
need to update them first. Run the following commands:

```
# First switch to the local branch you want to update:
git checkout <branch-name>

# Then pull the changes from the remote branch (on peer's fork):
git pull peerB <branch-name>

# Finally push the changes from your local branch to your remote branch (on your fork):
git push
```

**Note:**
The syntax for pushing to a remote branch is `git push <remote-alias> <branch-name>`, but usually
your local branches are set to track your fork's remote branches, which means that you can use the
shorter form `git push` to push to _your_ fork.

> Relevant git commands:
> - [git-checkout](https://git-scm.com/docs/git-checkout)
> - [git-pull](https://git-scm.com/docs/git-pull)
> - [git-push](https://git-scm.com/docs/git-push)

## Scenario 2:  An engineer (peerB) collaborating with your branch

This is an alternative option for an engineer when collaborating with your branch.

You must have an open PR against angular/angular for this alternative option. 

### Step 1. peerB adds a remote to your fork.
### Step 2. peerB fetches the writer's remote branch 
### Step 3. peer B creates a local branch based on your branch and makes the necessary edits.
### Step 3. peerB pushes changes back to your branch in GitHub fork and that will propagate changes to your PR.
### Step 4. Pull down peerB's changes to your local.
* In terminal, run:
```sh
     git pull origin <your-branch-name>
```
### Step 5. Review the changes and request for merge.



