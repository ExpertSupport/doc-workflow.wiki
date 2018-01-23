This page shows how to create your own fork of angular/angular repo and keep the fork up-to-date with the main repo.

## Creating a Fork

### Step 1: On GitHub, navigate to the angular/angular repository.
### Step 2: Click `Fork` located at the top-right of the page.

Now you have fork to the angular/angular repo.

## One time set-up for syncing fork

### Step 1: Create a local clone of your fork

### Step 2: Check the current remotes and add a remote to the upstream repository.

In terminal:
```$ git remote -v```

If you don't see your upstream in the above-listed remotes, you need to add a remote to the upstream repository.
```$ git remote add upstream https://github.com/otheruser/repo.git```


Tip: Syncing your fork only updates your local copy of the repository; it does not update your repository on GitHub.

Now, verify the newly added upstream.
 In terminal:
```$ git remote -v```

## Keep your fork in sync with upstream

It's good practice to regularly sync your fork with the upstream repository.


