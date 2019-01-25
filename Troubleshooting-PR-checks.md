# Troubleshooting PR build and merge issues

Bots are continually running to check various aspects of PRs, from permissions to merge readiness. A PR must pass all tests before it is ready for final approval review. It's also nice to resolve any check issues before any draft review. 

## Status of PR checks

Look at the bottom of the PR comments thread to see the status of the PR checks. 

Ensure that `Travis CI` and `Circle CI` are green.

## Resolving CLA issues

You have a CLA issue if:

* The PR check summary reports CLA failed:

![PR check CLA failed](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-cla.png)

* The label "cla: no" is set: 

![label cla no](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-cla-no.png)

Typically the googlebot also includes a comment with more details about the CLA failure:

![cla error details](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-cla-details.png)

There are two kinds of CLA issues:

* CLA was not signed. The PR submitter and everyone who has a commit on this PR must sign the CLA. For information about signing the CLA and verifying that it is signed, see Getting Started and Testing Your Setup.

* Someone other than the PR submitter authored a commit. This is the most common issue. For example, Sreevani submitted the PR, but Rebecca authored a commit. Resolution is two steps: 
1. Look to see who else authored a commit. Ask that person to add a comment in the PR saying: "I am ok with my commits being contributed to this project."
2. Tag Jennifer Fell and ask her to change the CLA status. 

## Resolving CircleCI issues

### Rerunning test workflows

To rerun CircleCI test workflows, you need to connect GitHub to CircleCI, and you must be logged in to CircleCI. Generally, after you connect them, whenever you are logged in to GitHub, GitHub will pass login information to CircleCI for you when you open CircleCI from GitHub. 

To set up the connection:
1. In GitHub web client, in a PR, scroll to the CI tests, and click on *Details* for any CircleCI test.
2. If *Rerun workflow* is inactive, click the icon in the top right of the screen to open the menu. Choose *User settings.*
3. In the GitHub section, click *Connect.*
4. Enter your GitHub login information (username and password). If prompted, save changes. 
5. Now go back to your original PR and repeat Step 1. This time *Rerun workflow* should be active. Click that button to restart the failed workflow. 



### Commit message issues

The most common CircleCI issue is a bad commit message. If you have a bad commit message, CircleCI lint will fail with the following error:

![circleci lint error](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-circleci-lint.png)

(If you have another kind of error, see Resolving Other Issues below.)

Click details to display the log:

![circleci lint details](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-details-circleci-lint.png)

Scroll down in the log to see the error: 

![circleci commit message error](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-circleci-lint-commitmsg.png)

To resolve a commit message error, you'll need to amend the commit. See elsewhere on this wiki for information about committing messages. 

## Resolving other issues

1. Click the `Details` link on the right side of the status and look at the logs. 
1. Check that things work locally.
1. Check that your current files locally match what's in the PR.
1. Check the #caretaker slack channel to see if there are global build issues, not specific to your PR. Search for Travis, CI, or other keywords from the check that is failing. 
1. Check with Jennifer.
1. Check with George, or Pete.

### Code format errors

If there are formatting errors in code files, they can cause either or both of the `CircleCI lint` and `Travis build` to fail.
These seems to be mostly white-space errors. For docs, this is most likely to happen in:

 a) API doc comments in source files in `packages/` subdirs. These are not allowed to have any trailing white spaces on any line, and must also have the proper indentation.

 b) Example code in the `examples/` subdirs. The rules for whitespace in these are a bit different - for instance, you must have padding spaces between the curly braces in `import` statements, while this would be an error in a source code file.  

The details log will tell you exactly what is failing. The `CircleCI lint` log highlights the offending line in red and shows you the correct spacing in green, while the `Travis build` log gives you an error message with the line number and column in which the offending white space occurs.



You can try running `yarn gulp format` to automatically correct the formatting of source code files in your current branch. It does not touch examples.

## Fixing a "stuck" Travis or CircleCI 

Sometimes when Travis or CircleCI keep failing for no apparent reason or something we can't control, it helps to trigger them to restart. 

* Option 1: Rebase and squash.

* Option 2: Try  `git commit --amend && git push --force-with-lease`
to retrigger the builds. Sometimes it take two force-pushes.

## Pull approve isn't updating

There is a known problem in which sometimes pull approve status isn't updated. See issue 27199. https://github.com/angular/angular/issues/27199 

## Issues with rebasing on master

Sometimes you need to rebase on latest master to get CI green. 

Sometimes you think that you did, but things still fail. One exchange: 

Author: I merged latest master branch, but build is still failing. 

```
INVALID COMMIT MSG: "Merge branch 'master' of https://github.com/angular/angular into change-css-syntax"
 => ERROR: The commit message does not match the format of '<type>(<scope>): <subject>' OR 'Revert: "type(<scope>): <subject>"'
```

Engineer: You merged master into your branch, which creates a "merge commit" with an auto-generated message that does not pass linting. We use a rebase-based workflow in Angular, so you should rebase your branch on master (instead of merging).

You can remove the last commit (the merge commit) and rebase on master with:

```
git checkout change-css-syntax
git reset --hard HEAD~1
git rebase master
```

## When will my change show up on angular.io?

Your PR was merged, so when should you see the new or changed doc on angular.io?

Docs are released on every merge (more or less). Every commit that is merged into master or the stable branch (or one of the archived branches) is automatically deployed, unless there is a newer commit on the same branch.