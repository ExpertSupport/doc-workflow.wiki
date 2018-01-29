Pre-requisite: [Configure GitHub](Set-up-GitHub-and-Git) and [associated tools](Set-up--Tools).

Follow the steps below to set up Angular.io repo locally for the first time.

1. [Create a fork of angular/angular repo](Create-and-Maintain-a-Fork#create-a-fork)
1. Perform [one-time set up](Create-and-Maintain-a-Fork#one-time-setup)
1. Go to your current project directory, `cd angular`
1. `cd aio`
1. `yarn setup`
1. `yarn start`
1. Open a new terminal tab or window in the same directory.
1. `yarn docs-watch` in new tab.
1. Open a third tab or window so you can issue git commands as you work. 
1. `git checkout -b yourname-branch-topic` (The -b flag creates a new branch. Omit it for an existing branch.)


**In Chrome (best browser to work in):**

1. Go to localhost:4200

_Note: Always view your work in the browser to make sure nothing breaks from your edits. As you work, toggle over to Chrome frequently so that if the page does break, you know which edit might have caused the issue._

##Travis setup

Question DPB: What do we need to do to be set up with Travis-ci?