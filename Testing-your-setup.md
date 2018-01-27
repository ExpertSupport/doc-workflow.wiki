# Why test your setup?

You followed all of the instructions in the "Setting Up Your Work Environment" on the Home page. {link} How do you know whether it is all ready to go? Maybe it has been a while since you originally set it up. This page lists a few simple tasks to do to check to make sure all is ready.

## Testing your GitHub account

### Do you have an account? 

1. Go to the [angular/angular repo in GitHub](https://github.com/angular/angular). 
1. Look in the upper right corner of the window. If you are logged in, you'll see your picture. Click the down arrow next to your picture to verify the account under which you are logged in. ![account name](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-name.png)

* If you don't have an account, create one. {link}
* If you're not logged in, log in. 
* If you're logged in under an account that you don't use for Angular work, then log out and log in under that account. 
 
### Are you set up for Two Factor Authentication (2FA)?

Check your GitHub profile to ensure that your account is configured for (requires) Two-factor Authentication:
1. Look in the upper right corner of the window. Click the down arrow next to your picture. 
1. From the menu, choose Settings. ![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)
1. In the Personal Settings, choose Security.
1. Ensure that the Two-Factor Authentication status is set to on. 
 
![2FA](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-2FA.png)

If you are not, see the GitHub help topic [Securing your account with two-factor authentication](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/). The help offers several options for settings up 2FA. The easiest is "Configuring two-factor authentication via text message," but it requires that you always have your phone nearby to receive text messages when you log into GitHub. 

### Are you a member of the Angular and Expert Support groups? 

Go to your profile. ![Account Profile menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-profile.png)

In the left column, under your name and picture, check to see if you have the Angular and Expert Support logos under "Organizatons". 

![Organization from profile](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-org-prof.png)

For more details:
1. Look in the upper right corner of the window. Click the down arrow next to your picture. 
1. From the menu, choose Settings. 
1. In the Personal Settings, choose Organizations.
1. Ensure that Expert Support and Angular are in your list of organizations. 

![Organization from settings](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-org-details.png)

If you aren't in Expert Support, send a Slack message to @kapunahelewong to request adding you. If you aren't in Angular, send a Slack message to @jenniferfell, and she will request access for you. 



## Testing your Angular permissions.

### Did you sign the "Contributor License Agreement" with Google?

1. Go to the "Signing the CLA" section of [CONTRIBUTING](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#cla).
1. Follow the link for [individuals](http://code.google.com/legal/individual-cla-v1.0.html). 
1. Scroll to the bottom of the "Google Individual Contributor License Agreement" and click the button Managing Your Agreements. If this button does not appear, then you have not signed the CLA. {do this}
1. Verify your information in the Contributor License Agreements page.

![Test CLA](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-CLA.png)

## Testing your setup

### Checking versions of yarn and node

Check your version of yarn. 
1. Go to [Prerequisite Software](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md#prerequisite-software) in "Building and Testing Angular." 
1. See the step for Yarn. Click the link to [package.json](https://github.com/angular/angular/blob/master/package.json).
1. In package.json, search for "yarn." Supported versions are listed in under "engines". 
1. In a command window, enter "[yarn versions](https://yarnpkg.com/en/docs/cli/versions)". Note the plural. This returns the installed versions. Compare the "yarn:" version to the supported versions in package.json. 

JF: Where do I find out how to update yarn?


Check your version of node.js. 
1. Go to [Prerequisite Software](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md#prerequisite-software) in "Building and Testing Angular." 
1. See the step for Node.js. Click the link to [package.json](https://github.com/angular/angular/blob/master/package.json).
1. In package.json, search for "node." Supported versions are listed in under "engines". 

JF: I'm not sure how to check for the node version that I have installed. I read and tried this but it seemed to actually try to install or do some work, not just print the version: https://www.npmjs.com/package/check-node-version. I think the check for yarn version also lists a node version, so is that sufficient?

JF: Where do I find out how to update yarn?

### Testing end-to-end by performing documentation tasks

The best way to know your setup is working is to make an edit to the docs and push it up.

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