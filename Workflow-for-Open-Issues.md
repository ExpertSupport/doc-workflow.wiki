Angular stakeholders, community members, and team members request changes to the Angular platform and docs by [opening issues in GitHub](https://github.com/angular/angular/issues). 

This document describes the process that we use to triage and address open issues that affect docs. It does not replace the general Angular process for triaging and addressing open issues. Instead, it explains how to work with doc issues specifically in the context of that overall Angular process. 

## Workflow overview

1. Primary (level 1) triage: Primary triage focuses on routing the issue to the correct part of the Angular team. Caretaker assigns one or more `comp:` labels to issues. The `comp:` label is used to indicate which component owners within the Angular team are responsible for further triage and potential changes related to the issue. 

1. Secondary (level 2) triage: Secondary triage focuses on validation and prioritization of issues. The docs lead (or any team member assigned to help triage open issues) reviews doc-related issues, specifically issues with the following `comp:` labels:
    * comp: docs
    * comp: docs/api
    * comp: examples

1. Assignment: The docs lead is responsible for assigning open issues to writers for work. Assignment is based on priority, area affected, and size of the work. 
    * Triage assist: Sometimes an open issue is assigned to a writer to complete the triage process, especially for complex issues. 
    * Top of stack: If an issue is high priority and someone is available to work on it right away, the issue might be assigned as soon as it's triaged.
    * Volunteer: Writers are welcome to search for issues related to work they are currently doing and assign those issues to themselves. 
    * Backlog: As part of sprint planning, open issues may be assigned from the backlog of issues. 

1. From here, it's a standard writing project. See [Starting a New Project](Starting-a-New-Project)
Note: If someone from the community has volunteered to work on the issue, then "working on it" might mean helping that community member as needed, rather than doing the work directly. 

## Secondary triage for docs

When I read an issue, I want to know that I don't have to read it again to understand how to bring it into our workflow.

During secondary triage, I'm positioning for being able to: 
* Do the work in an efficient way
* Identify areas of doc that have the most issues
* Understand the kinds of issues that come up most often
* Nuture community contributions immediately

Things I do during L2 triage: 

1. Comp: Is this really a doc issue (not a code issue)? If so, should the issue also have additional comps, such as `comp: examples`, `comp: docs/api`, or a technical component added (such as `comp: elements`)?

1. Type: Bug/fix or feature **(required for L2 triage)**

1. Assign severity **(required for L1 triage of bugs, optional for features)**

1. Assign frequency **(required for L1 triage of bugs, optional for features)**

1. Subtype: What's really going on from a doc POV? Editorial problems are "bugs" in the sense that grammar and style have rules that can be broken, but they don't usually stop the reader from being successful. Quite often doc isn't wrong, but it's not clear or it's not complete, which can both be considered feature requests but not the same as "hey, there's no doc for elements." So, I've added subtypes to help us size work and understand some trends. Editorial issues, clarification needed, completeness, deprecated feature not removed from docs, best practice changed (there's a better way now), info architecture (couldn't find it or wasn't where they expected).

1. Doc area: "Doc" is equivalent in scope to the 15+ code comps. Some docs issues have a corresponding technical comp, so that helps identify subareas. BUT... >50% of the comp: docs issues don't have an associated technical area that is specific enough to help us find and assign work on groupings of doc issues. So I'm adding a comment with docsarea= so I can do searches to find all issues related to ngmodules, tutorial, getting started, rxjs/observables, etc. Think of these as testing some pseudo-labels.

1. Filename: If it's not already in the issue in a searchable way, I add the doc filename as a comment, so I can search on it later. It's more efficient to fix all issues on the same file at the same time, so this will also help us group and work on the issues efficiently.

1. Has related issue? Can I clean up and consolidate duplication? This comes from memory right now, but the filename and doc area classifications will make it easier to find relationships in the future.

1. Has PR?:  Is there a related PR? If so, link and set the `state: Has PR` label.

1. Has community volunteer? If someone from the community has clearly said they will handle this issue or has opened a PR with a fix, add `state: community`.

1. Action? Is there something quick we can or should do right now? Is there something we can follow up on right now to see if we can close it (fixed or not something eng wants to do) or assign writer to understand and refine backlog related to recent work (service worker, elements, animations). I add a comment with any notes if this is something we can and should resolve soon.

## Reminders

For issues assigned to you:

* Keep the labels up-to-date. 

* Keep a link between the current PR and the issue.

* Close the issue after the PR is merged and released. 


## Useful links

* [Submitting an Issue](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#submit-issue)
* [Triage and Labels](https://github.com/angular/angular/blob/master/docs/TRIAGE_AND_LABELS.md)
* [Docs issues](https://github.com/angular/angular/issues?q=is%3Aopen+is%3Aissue+label%3A%22comp%3A+docs%22)
* [Triaging dashboard](https://docs.google.com/spreadsheets/d/1wRKULD4fNE1WrmzaXuwiR8p4cDQVw0BPdrY0R3xg1pU/edit#gid=1398674564) (internal only)

