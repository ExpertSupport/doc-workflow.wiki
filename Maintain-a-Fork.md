This page shows how to keep your fork up-to-date with the angular/angular repo.

It's good practice to regularly sync your fork with the upstream repository. Follow the steps below to keep you fork updated on a regular basis.

### Step 1: Go to your current project directory.
### Step 2: Checkout master
> Relavent git commands
> - [git-checkout](https://git-scm.com/docs/git-checkout)
### Step 3: Sync your local repository with the upstream.

This involves two steps: first, fetch from remote and then merge the desired branch into your local branch.
 
#### Fetching

Fetching from the remote repository will bring in its branches and their respective commits. After fetch, we will have upstream's master branch stored in our local branch.

  * In terminal run: ```git fetch upstream```

![fetch](https://github.com/ExpertSupport/doc-workflow/blob/master/img/git-fetch.png)

> Relavent git commands
> - [git-fetch](https://git-scm.com/docs/git-fetch)

#### Merging

After you fetch from the upstream, merge the desired branch changes into our local branch. This brings your local repository's branch into sync with the upstream repository, without losing your local changes.

  * In terminal run: ```git merge upstream/master```

*Important:* Syncing your fork only updates your local copy of the repository; it does not update your repository on GitHub. So, now you have to push this to your GitHub Fork.

> Relavent git commands
> - [git-merge](https://git-scm.com/docs/git-merge)

### Step 4: Push your changes to your GitHub fork
To push your changes to the online repository (master), in terminal run:

```git push origin master```

> Relavent git commands
> - [git-push](https://git-scm.com/docs/git-push)