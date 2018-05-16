This is a high-level workflow for taking an issue that comes in from the community regarding aio and reflecting the appropriate changes in aio. This one assumes that there is no engineering work to do to resolve the issue. It's a doc-only change.

1. L1 Triage (#caretaker)
1. L2 Triage (KW & JF)
1. Assign to writer (JF)
1. Open PR (writer)
1. Make changes that resolve the issue (writer)
1. Ask for preliminary review (writer)
1. Make additional changes (writer)
1. Ask for final review and approval (writer)
1. Final review and approval (Jennifer + lead engineer for the component)
1. Submit for merge (one of the approvers)
1. More steps to get to published on aio (bots, #caretaker)
1. Verify doc is published (Writer)
1. Clean up project (writer)

Here are some of the details.

## L1 Triage
The caretaker looks at each incoming issue and tags the issue with the component affected by the issue. For example, something that affects routing documentation would be tagged `comp:docs` and `comp:router`.

## L2 Triage
The component owners look at each issue tagged for their component and add additional tags. Mandatory labels are frequency and severity, from which priority is calculated. Jennifer is the owner of `comp:docs`. She and Kapunahele add tags such as easy, medium, hard. Label "state: needs eng input" is used to flag issues that require engineering input from the eng component owner to determine frequency, severity, etc. 

## Assign to writer
Right now all of these are implicitly assigned to Kapunahele. Eventually, she and Jennifer will explicitly assign these to the writer responsible for the issue.

## Start a new project
* See [Starting a new project](https://github.com/ExpertSupport/doc-workflow/wiki/Starting-a-New-Project).

## Make changes that resolve the issue (writer)
See [Daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work)) and [Iterating on a project](https://github.com/ExpertSupport/doc-workflow/wiki/Iterating-on-a-project).

`Note from Denny: It looks like there is a lot of overlap in Daily work and Iterating on a project. Can we combine them somehow?`

## Ask for preliminary review (writer)
See [Getting Drafts Reviewed ](https://github.com/ExpertSupport/doc-workflow/wiki/Getting-Drafts-Reviewed).

## Make additional changes (writer)
See [Process comments in a PR](https://github.com/ExpertSupport/doc-workflow/wiki/Process-Comments-in-a-PR).

## Ask for final review and approval (writer)
See [Submitting for Final Approval and Publication](https://github.com/ExpertSupport/doc-workflow/wiki/Submitting-for-Final-Approval-and-Publication).

## Do final review and approval (Jennifer and lead engineer for the component)
See {link}.

## Submit for merge (approver)
See {link to engineering docs on this}

## Publish (bots, #caretaker)
See {link to engineering docs on this}

## Validate published doc on aio (writer)

## Clean up project (writer)
See [Clean up after merge](https://github.com/ExpertSupport/doc-workflow/wiki/Cleaning-up-after-Merge).
