# Troubleshooting PR checks

Bots are continually running to check various aspects of PRs, from permissions to merge readiness. A PR must pass all tests before it is ready for final approval review. It's also nice to resolve any check issues before any draft review. 

## Status of PR checks

Look at the bottom of the PR comments thread to see the status of the PR checks. 

Ensure that `Travis CI` and `Circle CI` are green.

## Resolving CLA issues

There are two kinds of CLA issues:

* CLA was not signed. Resolution: Ensure that the author of this pull request (the submitter) and all commit authors have signed. See the information about getting started and testing your setup for more information about signing the CLA and verifying your signature. 

* Someone other than the PR submitter authored a commit. 
Resolution is two steps: 
1. Look to see who else authored a commit. Ask that person to add a comment in the PR saying: "I am ok with my commits being contributed to this project."
1. Tag Jennifer Fell and ask her to change the CLA status. 


## Resolving other issues

1. Click the `Details` link on the right side of the status and look at the logs. 
1. Check that things work locally.
1. Check that your current files locally match what's in the PR.
1. Check the #caretaker slack channel to see if there are global build issues, not specific to your PR. Search for Travis, CI, or other keywords from the check that is failing. 
1. Check with Jennifer.
1. Check with Kapunahele, George, or Pete.
