# Why test your setup?

After following the steps in [Getting Started](https://github.com/ExpertSupport/doc-workflow/wiki/Getting-Started), you need to test whether your setup is working. This page lists a few simple tasks to test your setup.

## Test your GitHub account

### Do you have an account? 

1. Go to the [angular/angular repo in GitHub](https://github.com/angular/angular). 
1. Look in the upper right corner of the window. If you are logged in, you'll see your picture. Click the down arrow next to your picture to verify the account under which you are logged in. ![account name](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-name.png)

* If you don't have an account, see [Set up a GitHub account](https://github.com/ExpertSupport/doc-workflow/wiki/Set-up-your-GitHub-account).
* If you're not logged in, log in. 
* If you're logged in under an account that you don't use for Angular work, then log out and log in under that account. 

### Are you set up for Two Factor Authentication (2FA)?

Check your GitHub profile to ensure that your account is configured for (requires) Two-factor Authentication:
1. Look in the upper right corner of the window. Click the down arrow next to your picture. 
1. From the menu, choose **Settings**. ![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)
1. In the Personal Settings, choose **Security**.
1. Ensure that the Two-Factor Authentication status is set to on. 
 
![2FA](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-2FA.png)

If you are not, see the GitHub help topic [Securing your account with two-factor authentication](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/). The help offers several options for settings up 2FA. The easiest is "Configuring two-factor authentication via text message," but it requires that you always have your phone nearby to receive text messages when you log into GitHub. 

### Are you a member of the Angular and Expert Support groups? 

Go to your profile. ![Account Profile menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-profile.png)

In the left column, under your name and picture, check to see if you have the Angular and Expert Support logos under "Organizations". 

![Organization from profile](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-org-prof.png)

For more details:
1. Look in the upper right corner of the window. Click the down arrow next to your picture. 
1. From the menu, choose **Settings**. 
1. In the Personal Settings, choose **Organizations**.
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

## Test your setup

### Check yarn and upgrade if necessary

Check your version of yarn. 
1. Go to [Prerequisite Software](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md#prerequisite-software) in "Building and Testing Angular." 
1. See the step for Yarn. Click the link to [package.json](https://github.com/angular/angular/blob/master/package.json).
1. In package.json, search for "yarn." Supported versions are listed in under "engines", such as:
   ```
   "engines": {
   "node": ">=10.9.0 <13.0.0",
   "yarn": ">=1.21.1 <2"
   ```
   The supported versions may be represented as a range of versions. In the above example, the supported version of yarn is one that is greater than or equal to 1.21.1 but less than 2.
1. In a command window, enter `yarn -v`. Compare the yarn version to the supported versions in package.json. 

To update yarn to the latest version with brew:
```
brew upgrade yarn
```

To install a specific version of yarn such as 1.12.3: 
```
curl -o- -L https://yarnpkg.com/install.sh | bash -s -- --version 1.12.3
```

### Check your version of Node.js

1. Go to [Prerequisite Software](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md#prerequisite-software) in [Building and Testing Angular](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md#building-and-testing-angular). 
1. See the step for Node.js. Click the link to [package.json](https://github.com/angular/angular/blob/master/package.json).
1. In package.json, search for "node." Supported versions are listed in under "engines", such as:
   ```
   "engines": {
   "node": ">=10.9.0 <13.0.0",
   "yarn": ">=1.21.1 <2"
   ```
   The supported versions may be represented as a range of versions. In the above example, the supported version of Node.js is one that is greater than or equal to 10.9.0 but less than 13.0.0.
1. In a command window, enter `node -v`. Compare the node version to the supported versions in package.json.
1. If needed, upgrade Node.js by reinstalling it as described in [How to Update Node.js](https://hosting.review/tutorial/how-to-update-node/).

### Test end-to-end by performing documentation tasks

The best way to know your setup is working is to make an edit to the docs and push it up. In the terminal, perform the following steps:

1. Change the the `aio` directory within `angular`: `cd aio`.

1. Enter `yarn setup`. This operation may take over 5 minutes. During this operation you may see a lot of `info` and `warning` messages, including `gyp`-related `ERR` error messages that you can ignore.

1. Enter `yarn start` to start using yarn. Wait for all compiles and builds to finish. You should see `Compiled successfully`.

1. Open a new terminal tab or window in the same directory.

1. Enter `yarn docs-watch` in the new tab. Wait for yarn to run its processors and show the message `Started watching files in:` with the paths to `aio/content` and `packages`.

   Note for Mac users: If you encounter `ENFILE: file table overflow` while running this command, you may need to [Change Open Files Limit on OS X and macOS](https://gist.github.com/tombigel/d503800a282fcadbee14b537735d202c).

1. Open a third tab or window so you can issue git commands as you work. 

1. Enter `git branch` to show which branch is active -- indicated by an asterisk(`*`). If you have an active branch other than `master` you can use that branch, or create a new branch by entering `git checkout -b yourname-branch-topic` (The `-b` flag creates a new branch. Omit it for an existing branch.)

1. Open the docs in your editor, go to `aio/content/guide`, and make some edits to a file.

1. Go to localhost:4200 to see `aio` rendered, and navigate to the file you edited.



After working, go back to the third tab/window you’d opened in terminal and add, commit, and push. Here are helpful git commands:

1. `git add --all`
1. `git commit -m “docs(aio): the-edits-you-are-adding”`
1. `git push` (You’ll get an error the first time you try this if you don’t have a branch on GitHub that mirrors this one you’re working on. Just use the command that the error suggests.)

You can confirm your branch pushed to ExpertSupport/angular by going to [https://github.com/ExpertSupport/angular/branches](https://github.com/ExpertSupport/angular/branches)