Docs Workflow and Tools Workshops

# Schedule
* Jan 12: Workshop 1 - Validate tools setup and permissions
* Jan 17: Workshop 2 - Working on an open issue from start to finish (single writer flow, existing files)
* Jan 18: Workshop 3 - Collaboration Pt 1 (commenting, sharing .md file with other writers)
* Jan 23: Workshop 4 - Markdown, Adding new content (new files, navigation collaboration), maybe more on squashing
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
1. Everyone do daily start-of-day tasks. [Daily Startup](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Startup)

Details: Pull down master. No need to rebase, because we'll assume no projects in progress for this exercise.

1. Set up to work on the issue. See new page "[starting a new project](https://github.com/ExpertSupport/doc-workflow/wiki/Starting-a-New-Project)."

Publicly claim your intent. (Note: This isn't necessarily how all github teams work. Some don't create a PR until work is done. In Angular, and specifically in Angular docs, we'd like to have a PR as soon as work is owned and in progress, for tracking purposes.)

1. Next, make the real changes for your project/issue/PR. See "[daily tasks](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work) - editing and saving your work."

- Push any updates back up to the same PR. 


1. When you are ready for engineering review or peer review (prelim reviews, not final approval) - see [Getting Drafts Reviewed](https://github.com/ExpertSupport/doc-workflow/wiki/Getting-Drafts-Reviewed)
 

Question JF: What changes status at bottom of PR comment thread to "Review Requested"?

- Address any review comments. See [Processing comments in a PR](https://github.com/ExpertSupport/doc-workflow/wiki/Process-Comments-in-a-PR).
Explicitly respond to every comment in the PR (etiquette) and make file changes. 

- Push any updates back up to the same PR. 

- Inform reviewers that you're done.

Their approval isn't required. That comes next...


1. Then...when you are ready for final review and approval...see [Getting approval and publishing](https://github.com/ExpertSupport/doc-workflow/wiki/Review-for-Final-Approval). The big difference is WHO and the use of APPROVAL button by your approvers.  

Question JF: What changes status at bottom of PR comment thread to "Review Requested"?

Address any review comments.
Push any updates.
Inform reviewers.

** Reviewers must click button in github GUI to approve. 


In our workshop: We will get as far as...Jennifer has approved and we have tagged an engineer for approval review. If no code confirmation needed, Igor probably wants to see these before they release, so he's probably our eng.


Real world tips: (Jennifer to create new page)
When it's a more complicated issue or PR, you'll need to do some research and communication. You may need to confirm with original creator that you understand the issue. You might need to check with eng on whether or not we want to do this change, impact of change, etc. In general, this all happens in the comment thread. Completeness, openness. 

To do JF: Write up best practices for this as a separate doc on wiki. Kapunahele and Igor and Manu to confirm/review. Also, find/create a list of who leads what from engineering. Where to go when we don't know who? How do we know which eng owns each component (issues are tagged with component + doc).


Future workshops
1. Work through [Scenario 5](GitHub-Cookbook#scenario-5-a-writer-asked-me-to-review-hisher-work-which-heshe-has-pushed-to-expertsupportangular-how-do-i-collaborate-with-another-writer-on-the-same-md-file) (How do I collaborate with another writer on the same .md file?)
1. Work through [Scenario 6](GitHub-Cookbook#scenario-6-how-do-i-copy-edit-an-engineers-work) (How do I copy edit an engineer’s work)

