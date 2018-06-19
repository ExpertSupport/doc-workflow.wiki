

## Work in progress

Writer is actively working on the document, typically prior to it being ready for the first review. Feedback is not desired at this time. 

The PR exists to provide project-management visibility to the work in progress, ensure work is backed up with regular snapshots via commits, and sometimes to facilitate writer-led discussions about structure and scope.

PR status indicators:

* PR title prefix: `[WIP]`
* Label: `PR state: WIP`
* Label: `PR action:` No PR action label should be set. 
* Reviewers: None assigned

Additional PR labels:

* Label: `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate. This ensures that the PR is returned in the correct project management searches.

* Label: `PR target: master & patch` [(or other as appropriate)](Doc-PR-targets-and-releases) indicates the Angular release for which this content is intended. This lets reviewers know the context in which the content must be accurate.

Technical expectations:

* Mary Poppins will run with each push of changes. If it doesn't run, check for errors that would cause the doc to not build. If there are no errors and Mary Poppins still isn't running, set the label `aio: preview` to cause Mary Poppins to generate previews for this PR.

* Build will not be green. Minimally, pull-approve and `PR state: WIP` will cause errors.

## In review: Draft

Writer is actively seeking review feedback on the document. 

The PR exists to capture review feedback, facilitate discussion if there can be a difference of opinion, and capture the decisions made and actions taken based on feedback.

PR status indicators:

* PR title prefix: `[WIP]`
* Label: `comp: docs` and optionally also `comp: docs/api` or `comp: examples` as appropriate
* Label: `PR state: WIP`
* Label: `PR action: review` 
* Reviewers: Required reviewers are explicitly named in the Reviewers field. Optional reviewers can be named here or just invited in a comment or slack message.) Anyone who submits a review is automatically added to this field, even if they were not explicitly added by the writer. (This field includes both invited reviewers and people who have submitted reviews.)

Technical expectations:

* Mary Poppins will run with each push of changes
* Build will not be green. Minimally, pull-approve and `PR state: WIP` will cause errors.