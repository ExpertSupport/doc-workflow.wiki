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

## Scenario 2: How do I get my work reviewed by engineers via github?

To get your work reviewed by engineers, you need to [push](Daily-Tasks#step-5---push-your-work-up-to-github-) your changes to `ExpertSupport/angular` and then submit a PR to the angular/angular repo and tag all reviewers. 

Follow these steps to create and submit a PR:
1. Go to your repo on GitHub.
1. Click the `New Pull Request` button. There are several routes to creating a PR. This button is one. Another is in the branches tab where there is a `New Pull Request` button. If you've just pushed up, you might also see a green `New Pull Request` button. Any of these will take you to the same place 
1. For Angular, you will need to fill out the automatically generated form in the PR comments section. Fill everything out to the best of your ability. PR should have [WIP] prefix in title/description as shown below:
![WIP-title](https://github.com/ExpertSupport/doc-workflow/blob/master/img/wip-img.png)
1. Submit the PR. 
1. To let the appropriate person or people know about your PR, you can tag them in the PR as well as let them know on slack.

## Scenario 3: After I incorporate review feedback, what should I do for my updates to show in an existing PR?

If you have an existing PR, when you [push](Daily-Tasks#step-5---push-your-work-up-to-github-) changes to ExpertSupport/angular the related PR gets updated automatically.
![comments](https://github.com/ExpertSupport/doc-workflow/blob/master/img/rebecca-comments.jpg)

## Scenario 4: What is my workflow when I am assigned an open issue?

First execute steps in [Scenario 1](#scenario-1-what-is-my-git-workflow-when-i-am-working-alone-on-documentation),
 [Scenario 2](#scenario-2-how-do-i-get-my-work-reviewed-by-engineers-via-github), and [Scenario 3](#scenario-3-after-i-incorporate-review-feedback-what-should-i-do-for-my-updates-to-show-in-an-existing-pr). 
Once you are completed with Scenario 3, check the PR to make sure that both [Travis CLI](https://travis-ci.org/) build and [Mary Poppins](https://github.com/mary-poppins/mary-poppins) was run successfully.

You will see the following in your PR if Mary Poppins was successful:
[todo:image]

## Scenario 5: A Writer asked me to review his/her work, which he/she has pushed to ExpertSupport/angular. How do I collaborate with another writer on the same .md file?

### Step 1. *Clone* ExpertSupport/angular to your local.
 
 This will also add a Git remote called origin to ExpertSupport/angular.

### Step 2. Fetch and merge changes from the remote.

In terminal:
```sh
git pull origin master
```

### Step 3. Checkout your peer's working branch.

In terminal:

```sh
git checkout their-branchname
```

### Step 4. Perform a git rebase to ensure that the current checked out branch is up to date with the origin master.

In terminal:
```sh
git rebase origin/master
```

### Step 5. Copy edit his/her work and create a commit to track those changes.

### Step 6. Push the changes back to remote.

In terminal:
```sh
git push origin their-branch name
```
_Note_: Before pushing your changes back to your peer's branch, check with him/her to make sure that they are okay with it.
