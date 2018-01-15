# Workshop 1 Agenda

1. Run through [Getting Started](https://github.com/ExpertSupport/doc-workflow/wiki/Getting-Started) guide to ensure that you have: 
 * An account in GitHub
 * Installed Git
 * Installed VSC
 * Configured path to VSC
 * Installed node, npm, and HomeBrew (for Mac only)
 * Installed Yarn
 * Configured a terminal editor
 * Cloned ExpertSupport/angular 
 * Test your setup
2. Execute Scenario 1 from GitHub cookbook
3. Push your branch up to ExpertSupport/Angular

# Workshop 2 Agenda

Goal: Basic flow of addressing an open issue, from being assigned the issue through submitting a PR with the fixed doc. We'll use real open issues. Include getting peer review, processing comments, and submitting to Jennifer and lead engineer for approval. 

Before workshop:
1. Kapunahele/Jennifer assigns 1-3 open issues to each one of us.
1. Kapunahele makes sure ExpertSupport/Angular is current. 

During workshop:
1. Everyone do daily start-of-day tasks. [Daily Tasks](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Tasks)

Q: I assume that we need to rebase, but we're rebasing master, not a specific branch. This isn't covered in our Daily Tasks exactly, but I think is what we need to do to ensure local/remote is current before we make our branch for working on a new open issue.


1. Set up to work on the issue. 

Question JF: We need a more obvious content resource and flow here. 

- Create a new branch.

Question JF: Can we create a PR without a file attached? I think no, so we need to at least make a comment in 1 file and push to have something for the PR creation.

As soon as possible, I'd also like to see the PR created and linked to the issue. 
- Figure out which file(s) need to be changed.
- Open at least one file affected by the issue and make 1 comment or change. For this purpose, make the change your issue requests, because it's probably that easy. 
- Add,commit, push that file up. Push to ExpertSupport/Angular
- Open PR with that file with "[WIP]" as prefix of PR title. 
- Link open issue and PR. 
Publicly claim your intent. (Note: This isn't necessarily how all github teams work. Some don't create a PR until work is done. In Angular, and specifically in Angular docs, we'd like to have a PR as soon as work is owned and in progress, for tracking purposes.)

In real world, continue working, adding, committing, pushing. 
At various points, push updates to PR. 

Question JF: We need to know how to push things that don't have a PR and changes that do? Here we want only the PR path. 

(optional...we will do in our workshop)
When you are ready for engineering or peer review (prelim reviews, not final approval): 
- Ensure all Travis notices are green at bottom of comment thread. No build issues. If it's not all green, first check that things work locally and your current files locally match what's in the PR. If they match and work for you, then check with Jennifer or #caretaker to see if there are global travis issues. Final step: It's you. Why? Need George or Pete. 

- Assign reviewers to your PR (if not already assigned by JF). 
- Add comment tagging reviewers and asking for their input. 
Question JF: What changes status at bottom of PR comment thread to "Review Requested"?

Address any review comments. Explicitly respond to every comment in the PR (etiquette) and make file changes. 
Push any updates.
Inform reviewers.
Their approval isn't required. That comes next...

1. Process comments submitted to you through the GitHub web interface ([Scenario 3](GitHub-Cookbook#scenario-3-after-i-incorporate-review-feedback-what-should-i-do-for-my-updates-to-show-in-an-existing-pr)).

Then...when you are ready for final review...
- Ensure all Travis notices are green at bottom of comment thread. No build issues. If it's not all green, first check that things work locally and your current files locally match what's in the PR. If they match and work for you, then check with Jennifer or #caretaker to see if there are global travis issues. Final step: It's you. Why? Need George or Pete. 

- Assign approval reviewers to your PR (if not already assigned by JF). Approvers: Jennifer + your lead engineer
- Add comment tagging reviewers and asking for approval. 
Question JF: What changes status at bottom of PR comment thread to "Review Requested"?

Address any review comments.
Push any updates.
Inform reviewers.

Reviewers must click button in github GUI to approve. 

Remove [WIP] from title and label or tag for merge. 
Question JF: Who does this? Me after all approvals are complete? Or the PR owner?



In our workshop: We will get as far as...Jennifer has approved and we have tagged an engineer for approval review. If no code confirmation needed, Igor probably wants to see these before they release, so he's probably our eng.

1. Follow the steps in [Scenario 1: Working on a file that you own](https://github.com/ExpertSupport/doc-workflow/wiki/GitHub-Cookbook). 

Real world tips:
When it's a more complicated issue or PR, you'll need to do some research and communication. You may need to confirm with original creator that you understand the issue. You might need to check with eng on whether or not we want to do this change, impact of change, etc. In general, this all happens in the comment thread. Completeness, openness. 

To do JF: Write up best practices for this as a separate doc on wiki. Kapunahele and Igor and Manu to confirm/review. Also, find/create a list of who leads what from engineering. Where to go when we don't know who? How do we know which eng owns each component (issues are tagged with component + doc).

3. 

Future workshops
1. Work through [Scenario 5](GitHub-Cookbook#scenario-5-a-writer-asked-me-to-review-hisher-work-which-heshe-has-pushed-to-expertsupportangular-how-do-i-collaborate-with-another-writer-on-the-same-md-file) (How do I collaborate with another writer on the same .md file?)
1. Work through [Scenario 6](GitHub-Cookbook#scenario-6-how-do-i-copy-edit-an-engineers-work) (How do I copy edit an engineer’s work)

