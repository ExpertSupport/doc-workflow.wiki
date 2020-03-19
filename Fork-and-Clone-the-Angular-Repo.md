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
1.  Click the **Clone**  button under the repository name.
1.  In the Clone with HTTPs section, click to copy the clone URL for the repository.
1.  In a terminal, change to the directory (such as a project directory) that will hold your cloned fork directory (or use your home directory):
    ```
    cd your-project-directory
    ```
1.  In a terminal, type `git clone` and paste the URL you copied in the previous step.
    ```
    git clone https://github.com/your-github-username/angular.git
    ```

The local cloned fork is now in the `angular` directory within your project directory.

**Tip**: For more information about cloning, see [git-clone](https://git-scm.com/docs/git-clone).

### Step 2: Add a remote to the upstream repository.

1.  In a terminal, change to the cloned fork directory:
    ```
    cd angular
    ```
1.  Check to see the current remotes in the local cloned fork:
    ```
    git remote -v
    ```
    ![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/intial-remote.png)
     
1.  If you don't see `angular/angular upstream` in the remotes (as shown above), you need to add a remote to the upstream repository. In terminal, enter the following:
    ```
    git remote add upstream https://github.com/angular/angular.git
    ```
1.  Verify the newly added upstream by entering the following:
    ```
    git remote -v
    ```
    ![remote](https://github.com/ExpertSupport/doc-workflow/blob/master/img/verify-remote.png)

**Tip**: For more information about remotes, see [git-remote](https://git-scm.com/docs/git-remote).
