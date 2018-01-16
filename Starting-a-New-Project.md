The lesson assumes that you have already cloned [ExpertSupport/angular](https://github.com/ExpertSupport/angular) to your local and you are assigned an open issue.

### Step 1: Do your [daily setup](https://github.com/ExpertSupport/doc-workflow/wiki/Start-of-the-Day-Tasks).
### Step 2: Create a feature branch.

* In Terminal:

``` sh 
$ git checkout -b name-of-your-new-branch
```

### Step 2: Perform your [daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work) which includes creating/editing and saving .md files.

### Step 3: Link the PR with the issue number

1. Go to your repo on GitHub.
1. Click the `New Pull Request` button. There are several routes to creating a PR. This button is one. Another is in the branches tab where there is a `New Pull Request` button. If you've just pushed up, you might also see a green `New Pull Request` button. Any of these will take you to the same place. 
1. For Angular, you will need to fill out the automatically generated form in the PR comments section. Fill everything out to the best of your ability. Make sure to fill in the issue number.
PR should have [WIP] prefix in title/description as shown below:
![WIP-title](https://github.com/ExpertSupport/doc-workflow/blob/master/img/wip-img.png)
1. click “Create pull request”. 

### Step 4: (Optional): Perform a [daily shutdown](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Shut-Down) routine.

### Step 4: Get ready for peer review (engineer/writer)

Follow the steps below to get your work ready for review:

1. Ensure all Travis notices are green at bottom of comment thread. No build issues. If it's not all green, first check that things work locally and your current files locally match what's in the PR. If they match and work for you, then check with Jennifer or #caretaker channel to see if there are global travis issues. Final troubleshooting: It's you. Why? Need Kapunahele, George, or Pete.