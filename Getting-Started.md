This page contains information for new contributors to the Angular doc who need instructions on how to set up their work environment. 

JF 01/16/18: We need to figure out how to better integrate the public information with ESI-specific details, doc-specific details, and other notes that help those of us who are new and may need more details than what is in the public information. We need to do this in a way that doesn't duplicate key details in the public information. Public includes: [Contributing to Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md), [Building and Testing Angular](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md)

You need the following environment setup to work on the Angular docs: 

1. [Set up GitHub account](https://github.com/ExpertSupport/doc-workflow/wiki/Set-up-your-GitHub-account)
1. [Set up GitHub and Git](https://github.com/ExpertSupport/doc-workflow/wiki/Set-up-GitHub-and-Git)
1. Set up Tools
1. Set up Angular.io. repo setup.

## Angular.io. Repo Setup

Once you have configured the GitHub and installed all the required tools, follow the steps below to set up the `ExpertSupport/angular` repo locally for the first time.

**In terminal:**

1. `git clone https://github.com/ExpertSupport/angular.git`
1. `cd angular`
1. `cd aio`
1. `yarn setup`
1. `yarn start`
1. Open a new terminal tab or window in the same directory.
1. `yarn docs-watch` in new tab.
1. Open a third tab or window so you can issue git commands as you work. 
1. `git checkout -b yourname-branch-topic` (The -b flag creates a new branch. Omit it for an existing branch.)
1. You can open Visual Studio Code from the aio directory by typing `code .`
1. If this command doesn’t work, go to the VSC docs to configure terminal to recognize it: https://code.visualstudio.com/docs/setup/mac

**In Chrome (best browser to work in):**

1. Go to localhost:4200

_Note: Always view your work in the browser to make sure nothing breaks from your edits. As you work, toggle over to Chrome frequently so that if the page does break, you know which edit might have caused the issue._

##Travis setup

Question DPB: What do we need to do to be set up with Travis-ci?

