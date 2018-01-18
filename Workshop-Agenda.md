Docs Workflow and Tools Workshops

# Schedule
* Jan 12: Workshop 1 - Validate tools setup and permissions
* Jan 17: Workshop 2 - Working on an open issue from start to finish (single writer flow, existing files, requesting peer or engineer review, incorporating review comments submitted from the Github client)
* Jan 18: Workshop 3 - Collaboration Pt 1 (sharing .md files with other writers) and Working on multiple projects (branches)
* Jan 23: Workshop 4 - Markdown, Adding new content (new files, navigation collaboration), maybe more on squashing commits, maybe cleaning up at the end of a project
* Jan 25: Workshop 5 - Collaboration Pt 2 (sharing .md files with an engineer)
* Jan 30: Workshop 6 - Code snippet and example integration with docs (assumes eng is primary owner of ex code)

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
1. All: Complete Workshop 1 setup (Denny made a video)
1. Denny: Zoom link (and Denny/Jennifer to add to invite) instead of Hangouts


During workshop:

Group walkthrough of [Workflow: Open Issues](https://github.com/ExpertSupport/doc-workflow/wiki/Workflow:-Open-Issues).

1. Everyone do daily start-of-day tasks. [Daily Startup](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Startup)

Details: Pull down master. No need to rebase, because we'll assume no projects in progress for this exercise.

2. Set up to work on the issue. [Starting a New Project](https://github.com/ExpertSupport/doc-workflow/wiki/Starting-a-New-Project)."

Details: Publicly claim your intent by opening a PR. 

3. Draft the documentation updates for your issue. [Daily Tasks](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work)

4. Make your draft available for engineering review or peer review (prelim reviews, not final approval). [Getting Drafts Reviewed](https://github.com/ExpertSupport/doc-workflow/wiki/Getting-Drafts-Reviewed)
 
5. Address any review comments. [Processing Comments in a PR](https://github.com/ExpertSupport/doc-workflow/wiki/Process-Comments-in-a-PR).

Notes: Explicitly respond to every comment in the PR (etiquette) and make file changes. Push any updates back up to the same PR. Inform reviewers that you're done.

6. Request final review and approval. [Getting approval and publishing](https://github.com/ExpertSupport/doc-workflow/wiki/Review-for-Final-Approval).

Notes: Bot will assign approvers. If not, ask Jennifer. Reviewers must click button in github GUI to approve. 


Note: Workshop probably ends here, because engineering approval won't happen in this context.

7. If approvers request changes, go back to step 5. 

8. When approvers are satisfied, they approve and mark for merge. 

9. Bots and #caretaker handle publication.

Real world tips: (Jennifer to create new page)
When it's a more complicated issue or PR, you'll need to do some research and communication. You may need to confirm with original creator that you understand the issue. You might need to check with eng on whether or not we want to do this change, impact of change, etc. In general, this all happens in the comment thread. Completeness, openness. 

To do JF: Write up best practices for this as a separate doc on wiki. Kapunahele and Igor and Manu to confirm/review. Also, find/create a list of who leads what from engineering. Where to go when we don't know who? How do we know which eng owns each component (issues are tagged with component + doc).


# Workshop 3: Collaboration and Advanced Solo Work

In this workshop, we'll focus on:

* Collaboration between writers
* Working on more than one project (working in more than one branch) -- need new page

## Collaboration between writers

We'll focus on how to work on the same .md file, with ExpertSupport/angular as our shared fork. 

1. Denny will make a change to Judy's PR on browser versions and push up that change. Judy will incorporate that change.
1. Then let's create create a conflict. Denny and Judy make changes separately and both push up. Then Judy has to resolve. 
1. Judy will do the final checks and submit that PR for approval by JF and Igor. 

## Working on more than one project (working in more than one branch) -- need new page

Chalktalk and watching demo of Kapunahele work in two branches, confirm where she's working, find work that got "lost" in another branch, etc. 


# Future workshops
1. Work through [Scenario 5](GitHub-Cookbook#scenario-5-a-writer-asked-me-to-review-hisher-work-which-heshe-has-pushed-to-expertsupportangular-how-do-i-collaborate-with-another-writer-on-the-same-md-file) (How do I collaborate with another writer on the same .md file?)
1. Work through [Scenario 6](GitHub-Cookbook#scenario-6-how-do-i-copy-edit-an-engineers-work) (How do I copy edit an engineer’s work)

