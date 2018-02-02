# Troubleshooting PR checks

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
1. Tag Jennifer Fell and ask her to change the CLA status. 

## Resolving CircleCI issues (incl. commit messages)

The most common CircleCI issue is a bad commit message. 

1. If you have a bad commit message, CircleCI lint will fail:

![circleci lint error](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-circleci-lint.png)

2. Click details:

![circleci lint details](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-details-circleci-lint.png)

3. Scroll down to the log that that is open, displaying an error: 

![circleci commit message error](https://github.com/ExpertSupport/doc-workflow/blob/master/img/errors-circleci-lint-commitmsg.png)

To resolve a commit message error, you'll need to amend the commit. See elsewhere on this wiki for information about committing messages. 


## Resolving other issues

1. Click the `Details` link on the right side of the status and look at the logs. 
1. Check that things work locally.
1. Check that your current files locally match what's in the PR.
1. Check the #caretaker slack channel to see if there are global build issues, not specific to your PR. Search for Travis, CI, or other keywords from the check that is failing. 
1. Check with Jennifer.
1. Check with Kapunahele, George, or Pete.
