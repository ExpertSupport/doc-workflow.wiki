Pre-requisite: [Configure GitHub](Set-up-GitHub-and-Git) and [associated tools](Set-up--Tools).

To work on Angular docs, you need to have a copy of the angular/angular repo. Follow the steps below to set up Angular.io repo locally for the first time.

## Create a Fork

### Step 1: On GitHub, navigate to the [angular/angular](https://github.com/angular/angular) repository.

### Step 2: Click the `Fork` option located at the top-right of the page.
![fork-button](https://github.com/ExpertSupport/doc-workflow/blob/master/img/fork-button.png)

When it asks "Where should we fork this repository?", choose your user icon. Once it finishes forking, you’ll be taken to your copy of the angular/angular repository. You now have a fork to the angular/angular repo.

## Clone the fork and set up a remote (once only)
 
Before you can sync, you need to set up a remote that points to the upstream repository if you don't have one already.

### Step 1: Create a local clone of your fork

1.  On GitHub, navigate to your fork of the angular/angular repository.
1.  Click the `Clone`  button under the repository name.
1.  In the Clone with HTTPs section, click to copy the clone URL for the repository.
1.  In a terminal, change to the directory that should hold your cloned fork (or use your home directory).
1.  In a terminal, type `git clone` and paste the URL you copied in the previous step.
        
          ```git clone https://github.com/your-github-username/angular.git```

> Relavent git commands
> - [git-clone](https://git-scm.com/docs/git-clone)

### Step 2: Add a remote to the upstream repository.

   * In terminal:
     ```$ git remote -v``` to see the current remotes in your local repository.
     
      ![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/intial-remote.png)

    * If you don't see angular/angular upstream in the above-listed remotes, you need to add a remote to the upstream repository. In terminal:

    ```$ git remote add upstream https://github.com/angular/angular.git```

   * Now, verify the newly added upstream.
    
     ```$ git remote -v```
       
![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/verify-remote.png)

> Relavent git commands
> - [git-remote](https://git-scm.com/docs/git-remote)