This page shows how to create your own fork of angular/angular repo and keep it up-to-date with the angular/angular repo.

## Create a Fork

### Step 1: On GitHub, navigate to the [angular/angular](https://github.com/angular/angular) repository.

### Step 2: Click the `Fork` option located at the top-right of the page.
![fork-button](https://github.com/ExpertSupport/doc-workflow/blob/master/img/fork-button.png)

When it asks "Where should we fork this repository?", choose your user icon. 
Once it finishes forking, you’ll be taken to your copy of the angular/angular repository.

Now you have fork to the angular/angular repo.

## One-time Setup 
Before you can sync, you need to set up a remote that points to the upstream repository if you don't have one already.

### Step 1: Create a local clone of your fork

* On GitHub, navigate to your fork of the angular/angular repository.
*  Click the `Clone`  button under the repository name.
*  In the Clone with HTTPs section, click to copy the clone URL for the repository.
*  In a terminal, type `git clone` and paste the URL you copied in the previous step.
        
          ```git clone https://github.com/your-github-username/angular.git```

### Step 2: Add a remote to the upstream repository.

   * In terminal:
     ```$ git remote -v``` to see the current remotes in your local repository.
     
      ![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/intial-remote.png)

    * If you don't see angular/angular upstream in the above-listed remotes, you need to add a remote to the upstream repository. In terminal:

    ```$ git remote add upstream https://github.com/angular/angular.git```

   * Now, verify the newly added upstream.
    
     ```$ git remote -v```
       
![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/verify-remote.png)
## Keep your fork in sync with upstream

It's good practice to regularly sync your fork with the upstream repository. Follow the steps below to keep you fork updated on a regular basis.

### Step 1: Go to your current project directory.
### Step 2: Checkout master
### Step 3: Sync your local repository with the upstream.

This involves two steps: first, fetch from remote and then merge the desired branch into your local branch.
 
#### Fetching

Fetching from the remote repository will bring in its branches and their respective commits. After fetch, we will have upstream's master branch stored in our local branch.

  * In terminal run: ```git fetch upstream```

![fetch](https://github.com/ExpertSupport/doc-workflow/blob/master/img/git-fetch.png)

#### Merging

After you fetch from the upstream, merge the desired branch changes into our local branch. This brings your local repository's branch into sync with the upstream repository, without losing your local changes.

  * In terminal run: ```git merge upstream/master```

*Important:* Syncing your fork only updates your local copy of the repository; it does not update your repository on GitHub. So, now you have to push this to your GitHub Fork.

### Step 4: Push your changes to your GitHub fork
To push your changes to the online repository (master), in terminal run:

```git push origin master```