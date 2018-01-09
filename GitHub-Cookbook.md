This page provides instructions on how to perform the basic GitHub scenarios you will find while contributing to Angular docs.

## Scenario 1. What is my Git workflow when I am working alone on documentation?

### Step 1: Clone the repo you want to make contributions to.
In Terminal:
```sh
$ git clone the-angular-repo-you-want-to-clone
```

### Step 2: Create a feature branch

* In Terminal:

``` sh 
$ git checkout -b name-of-your-new-branch
```

### Step 3: Pull latest changes from the origin to your local

```sh
$ git pull origin master
```

### Step 4: Perform your [daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Tasks).

### Step 5: Push back the latest commits from rebase.

Do a push --force after rebasing
```sh
$ git push --force
```
### Step 6 (Optional): Perform a [daily shutdown](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Shut-Down) routine.