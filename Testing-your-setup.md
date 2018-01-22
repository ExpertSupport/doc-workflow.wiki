# Why test your setup?

You followed all of the instructions in the "Setting Up Your Work Environment" on the Home page. {link} How do you know whether it is all ready to go? Maybe it has been a while since you originally set it up. This page lists a few simple tasks to do to check to make sure all is ready.

## Testing your GitHub account

### Do you have an account? 

Log in to GitHub. 

If you can't log in, create a GitHub account. {link}

### Are you set up for 2 Factor Authentication (2FA)?

{How test}

If you are not, {instructions about what to do to set it up.}

### Are you connected to Angular and Expert Support? 

Go to your profile. In the left column, check to see if you have the Angular and Expert Support logos under "Organizatons". 

If you aren't in Expert Support, send a Slack message to @kapunahelewong to request adding you. If you aren't in Angular, send a Slack message to ?? to request adding you.

## Testing your Angular permissions.

### Did you sign the "Contributor License Agreement" with Google?

{How test}

If you have not signed yet, {do this}.


## Testing your setup

The best way to know your setup is working is to make an edit to the docs and push it up.

**In terminal:**

1. In `aio` do `yarn setup`
1. `yarn start`
1. Open a new terminal tab or window in the same directory.
1. `yarn docs-watch` in new tab.
1. Open a third tab or window so you can issue git commands as you work. 
1. `git checkout -b yourname-branch-topic` (The -b flag creates a new branch. Omit it for an existing branch.)
1. Open the docs in your editor.
1. Go to aio/content/guide to get to the guides.
1. Do work.
1. Go to localhost:4200 to see `aio` rendered.

After working, go back to the third tab/window you’d opened in terminal and add, commit, and push. Here are helpful git commands:

1. `git add --all`
1. `git commit -m “docs(aio): the-edits-you-are-adding”`
1. `git push` (You’ll get an error the first time you try this if you don’t have a branch on GitHub that mirrors this one you’re working on. Just use the command that the error suggests.)

You can confirm your branch pushed to ExpertSupport/angular by going to [https://github.com/ExpertSupport/angular/branches](https://github.com/ExpertSupport/angular/branches)