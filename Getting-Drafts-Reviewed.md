To get your work reviewed:

### Step 1. Push your changes to your branch in fork.
 If you already have an existing PR for the branch you are working on, the PR gets updated automatically when you push your changes to your branch.

### Step 2. Make sure PR labels are correct.

* Double-check `comp: docs`, `comp: docs/api`, `comp: examples`
* Set `PR action: review`
* If it's still an early draft, keep `PR state: WIP` and `[WIP]` prefix on subject. If it's a candidate for release, remove all "WIP" references. 


### Step 2. Check your PR to make sure that both [Travis CLI](https://travis-ci.org/) build and [Mary Poppins](https://github.com/mary-poppins/mary-poppins) was run successfully.

 1. Ensure that [Mary Poppins](https://github.com/mary-poppins/mary-poppins) ran recently, so there is a current preview. If you've pushed changes, waiting an hour, and she `Travis CI` and `Circle CI` are green at bottom of the comment thread. If it's not all green, check the `Details` link (on the right side of the status) and look at the logs. 
Check that things work locally and your current files locally match what's in the PR. If they match and work for you, then check with Jennifer or #caretaker channel to see if there are global travis issues. Final troubleshooting: It's you. 



### Step 3. Formally request review

1. Assign reviewers to your PR.
2. In a comment, address the reviewers by tagging them. Then provide a description of what you need from them. 

Always include Jennifer as a reviewer. 

**Tip for reviewers**
If you’re reviewing someone else’s PR, and you want to look at just the .md file or just the example code, GitHub lets you filter in the Files view: https://twitter.com/github/status/1070048985602117632?s=19

### Step 4. Let the appropriate person or people know about your review
Tag them in the PR as well as let them know on slack. Ask them if they can review by a certain date or ask for a date when they think they can be done. Ask if they have any questions about the review. 


