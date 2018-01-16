The lesson assumes that you have already cloned [ExpertSupport/angular](https://github.com/ExpertSupport/angular) to your local and you are assigned an open issue.

### Step 1: Do your [daily setup](https://github.com/ExpertSupport/doc-workflow/wiki/Start-of-the-Day-Tasks).
### Step 2: Create a feature branch.

* In Terminal:

``` sh 
$ git checkout -b name-of-your-new-branch
```
### Step 2: Create a PR for the issue you are working on
1. Figure out the files that need to be modified to fix the issue.
1. [Open](Daily-Work#step-1---open-vsc-with-files-you-want-to-work-on) one of those files in an editor.
1. Near the top of the file, add a comment with the issue number. This will create a diff on the GitHub for you to start a PR.


### Step 2: Perform your [daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work) which includes creating/editing and saving .md files.

### Step 3: (Optional): Perform a [daily shutdown](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Shut-Down) routine.

### Step 4: Get ready for peer review (engineer/writer)

Follow the steps below to get your work ready for review:

1. Ensure all Travis notices are green at bottom of comment thread. No build issues. If it's not all green, first check that things work locally and your current files locally match what's in the PR. If they match and work for you, then check with Jennifer or #caretaker channel to see if there are global travis issues. Final troubleshooting: It's you. Why? Need Kapunahele, George, or Pete.