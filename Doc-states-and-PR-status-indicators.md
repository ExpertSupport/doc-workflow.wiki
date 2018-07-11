

## Work in progress

What's happening: Writer is performing major changes on the document. This is often true when a PR is first created, while the writer is getting the content ready for the first review. It may also be true after a first review if the writer is making substantial changes and wants to suspend feedback while those changes are being made. 

Feedback: Feedback is not desired at this time. 

PR purpose: The PR exists to provide project-management visibility to the work in progress, ensure work is backed up with regular snapshots via commits, and sometimes to facilitate writer-led discussions about structure and scope.

PR status indicators:

* PR title prefix: `[WIP]`
* Label: `PR state: WIP`
* Label: `PR action:` No PR action label should be set. 
* Reviewers: None assigned

Additional PR labels:

* `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate. This ensures that the PR is returned in the correct project management searches.

* `PR target:` If known, include. Can be omitted if the target release is not yet known. 

Technical expectations:

* Mary Poppins will run with each push of changes. If it doesn't run, check for errors that would cause the doc to not build. If there are no errors and Mary Poppins still isn't running, set the label `aio: preview` to cause Mary Poppins to generate previews for this PR.

* Build will not be green. The build will likely report errors related to `PR state: WIP`, the lack of a PR target, and the lack of an approval from a review in the pull-approve list.

## In review: Draft 

What's happening: Writer is actively seeking review feedback on the document. Writer may be making changes at the same time, updating the document "in real time" to address the feedback being submitted. Typically, changes are restricted to addressing review feedback. If major changes need to be made (such as structural changes, a new section added, re-work of an example), then the writer may close the review and return to work in progress (above).

* Partial draft: The content or example might not yet be complete. 
* Content complete draft: The content and example are complete.

Feedback: Feedback is requested at this time. The writer may have included a comment explicitly asking reviewers to focus on particular sections or aspects of the document, such as accuracy with respect to a new feature being added. This is the time to make suggestions about:

* Organization of information
* Appropriateness and coding style of examples
* Accuracy
* Best practices
* Completeness
* Clarity
* Visual effectiveness (use of diagrams, screen shots, tables, other visual aids)
* Related material (links to additional material for beginners, advanced info, alternatives, complementary subjects or APIs)
* Style (voice, tone, adherence to Angular and Google documentation style guides)

PR purpose: The PR exists to capture review feedback, facilitate discussion if there can be a difference of opinion, and capture the decisions made and actions taken based on feedback.

PR status indicators:

* PR title prefix: `[WIP]`
* Label: `PR state: WIP`
* Label: `PR action: review` 
* Reviewers: Required reviewers are explicitly named in the Reviewers field. Optional reviewers can be named here or just invited in a comment or slack message. Anyone who submits a review is automatically added to this field, even if they were not explicitly added by the writer. (This field includes both invited reviewers and people who have submitted reviews.)

Additional PR labels:

* `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate. This ensures that the PR is returned in the correct project management searches.

* `PR target: master & patch` [(or other as appropriate)](Doc-PR-targets-and-releases) indicates the Angular release for which this content is intended. This lets reviewers know the context in which the content must be accurate.

Technical expectations:

* Mary Poppins will run with each push of changes. If it doesn't run, check for errors that would cause the doc to not build. If there are no errors and Mary Poppins still isn't running, set the label `aio: preview` to cause Mary Poppins to generate previews for this PR.

* Build will not be green. The build will likely report errors related to `PR state: WIP`, `PR action: review`, and the lack of an approval from a review in the pull-approve list. Now is the time to start resolving all other build issues. 


## In review: Release candidate, approval requested

What's happening: The content and example are believed to be ready for release. The writer has incorporated all essential review feedback, responded to any feedback that was not incorporated, and opened related backlog issues for any important deferred work. The writer is seeking approval to release the content. 

Feedback: General feedback is not requested at this time. 

Approvals: The purpose of approval review is to find anything that would block release.

* Technical approval: The technical lead (or delegate) is asked to provide positive confirmation that the content and example are accurate. 

* Editorial approval: The lead writer (or delegate) is asked to provide positive confirmation that the content does not have any major problems with organization, clarity, or style. 

* Pull approval: If the PR requires pull-approval from someone who is not the technical lead or the lead writer, then someone in the correct pull-approve group is also included in this review stage. That person's approval should be requested by the lead writer *after* the technical lead and lead writer have already provided their approval. In the ideal world, this is a 5-minute process step, but the pull-approver obviously has the right to refuse approval for any reason, especially if she finds a problem with accuracy or positioning. 

PR purpose: The PR exists to prepare for release and communicate to the caretaker what should be released.

PR status indicators:

* PR title prefix: None. Remove `[WIP]` before asking for approval. 
* Label: No `PR state` label. Remove `PR state: WIP` before asking for approval. 
* Label: `PR action: review` [I'm conflicted. If we remove this label, the PR CI can go green, but we don't have an action indicator.) 
* Reviewers: Approvers are explicitly named in the Reviewers field. (Note: This field automatically includes both invited reviewers and people who have submitted reviews, so we can't clear it to just show the approvers.)
* Conversation: A comment has been added of this form: "@techapprover @docapprover @pullapprover : Hi. I've incorporated all review feedback, and I think this doc is ready for release. Please provide your approval or indicate any blocking issues. Thanks." 

Additional PR labels:

* `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate. This ensures that the PR is returned in the correct project management searches.

* `PR target: master & patch` [(or other as appropriate)](Doc-PR-targets-and-releases) indicates the Angular release for which this content is intended. This will let caretaker know where to merge the commits from this PR. 

Technical expectations:

* Mary Poppins will run with each push of changes. If it doesn't run, check for errors that would cause the doc to not build. If there are no errors and Mary Poppins still isn't running, set the label `aio: preview` to cause Mary Poppins to generate previews for this PR.

* Going into approval review, build will be green except for `PR action: review` and pull-approve. After approval review, it will be green except for `PR action: review`.  

## Marking for merge

1. Remove `PR action: review`. 

1. Verify that the build CI goes green. 

1. Add `PR action: merge`.



## Waiting for merge


What's happening: We're done. No changes are being made to the doc, other than those requested or needed by caretaker to facilitate merge. 

Feedback: Feedback is not requested at this time. 

Approvals: Approvals have been completed. 

PR purpose: The PR exists to communicate to the caretaker what should be released.

PR status indicators:

* PR title prefix: None. 
* Label: `PR state:` None. 
* Label: `PR action: merge`.
* Label: `PR action: merge-assistance`. Use this IFF you've already tried to resolve the build issues within the doc team and now need caretaker to help.
* Reviewers: Tech approver, editorial approver, and pull approver all have green check marks. 


Additional PR labels:

* `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate. This ensures that the PR is returned in the correct project management searches.

* `PR target: master & patch` [(or other as appropriate)](Doc-PR-targets-and-releases) indicates the Angular release for which this content is intended. This lets caretaker know where to merge the commits from this PR. ** Double-check the `PR target`. Measure twice, so caretaker only cuts once.**

Technical expectations:

* Mary Poppins is not important any more.

* Build must be green. 


## Released

What's happening: Users have access to the released content on angular.io.

Feedback: Open an issue.

PR purpose: The PR is closed. The PR contains a record of which commit(s) the caretaker merged. 


