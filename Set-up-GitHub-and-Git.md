## Set up your GitHub account profile

Pre-requisite:  [A GitHub account](Set-up-your-GitHub-account)

It's important to have a complete profile, so that others can easily recognize you, recognize your work, and contact you directly. 

1. Log into GitHub either via https://github.com or https://github.com/angular/angular. 
1. In the upper right corner, click the down arrow next to your picture. From the menu, choose Settings. 

![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)

1. Fill out your profile. Minimally include your full name and @ExpertSupport as the company. It's also good practice to include an email address, bio, and picture. 

![Account profile page](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-profile-01.png)

1. Click Update Profile to save your changes. 

## (Optional) Specify your GitHub settings

To configure your GitHub account:
1. Log into GitHub either via https://github.com or https://github.com/angular/angular. 
1. In the upper right corner, click the down arrow next to your picture. From the menu, choose Settings.  

![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)

1. In the left navigation, select Emails. GitHub allows you to specify one or more email addresses to notify when updates are made to issues and PRs that you own, contributed to, or are subscribed to. It also allows you to choose whether or not your email address is public. Because we don't have a shared address book with the Angular team, please consider making your email address public. A public email address makes it easier for Angular team members to contact you. 

![Account Settings Email](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-email.png)

1. In the left navigation, select Notifications. Use the defaults or modify to match your work style. 
1. Click Update Profile to save your changes. 

## Set up Two-Factor Authentication (2FA)

Google requires two-factor authentication (2FA) for all members of the Angular group. 

1. Log into [GitHub](https://github.com/angular/angular).
1. See the GitHub help topic [Securing your account with two-factor authentication (2FA)](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/). The help offers several options for settings up 2FA. The easiest is "Configuring two-factor authentication via text message." Note that this option requires that you always have your phone nearby to receive text messages when you log into GitHub.

## Generate a personal access token (API key)

You will need this for the Git command line. 

1. Log into [GitHub](https://github.com/angular/angular).
1. In the upper right corner, click the down arrow next to your picture. From the menu, choose **Settings**.  

![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)

1. In the left navigation, select **Developer settings**. 
1. In the Developer settings window, in the left navigation, choose [**Personal access tokens**](https://github.com/settings/tokens).
1. Click **Generate new token**. 
1. Enter a description for the token.
1. Turn on all of the scopes if you are the sole user/administrator of this GitHub account. (If not, check with your GitHub account administrator.) You must have at least the `repo` scope.
1. Scroll to the bottom of the page, and click **Generate token**. 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-new-token.png)

1. GitHub returns a new token. **Copy** this token to the clipboard and _immediately_ **Paste** it into and save it in a secure location (text file, Evernote file, wherever you can find it again when you need to enter it into Git at the command line). 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-token-confirm-copy.png)

If you ever need to regenerate your token, you can return to this settings page and click Edit. You cannot ever recover the original token. 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-token-list.png)

When you do a git push for the first time after setting up 2FA, you will be asked for a password. Use the token generated above for the password. 


## Become a member of the appropriate GitHub groups for Angular work

To ensure appropriate access to the Angular GitHub repo, your GitHub account must be added to the Expert Support and Angular groups. 

Contact Jennifer Fell or Kapunahele Wong to request access to Expert Support group. They will request access to the Angular group on your behalf. When you contact them, please provide your GitHub account name (such as @jenniferfell) and associated email address. 

After they confirm that your account has been added to those groups, verify your group membership by logging into GitHub, going to your account settings, and checking your Organization settings. 

![Account Settings Organization](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-org-details.png)

## Install Git

Before you start using [Git](https://git-scm.com/), you have to make it available on your computer. Even if it’s already installed, it’s probably a good idea to update to the latest version. The following information describes a local install that enables you to create and maintain git projects.

* [Getting Started - Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### Fix a problem with Mac OS X

On a Mac, you may need to install the Xcode Command Line Tools. See "Installing in macOS" in [Getting Started - Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). 

If you get the error `xcrun: error: active developer path ("/Applications/Xcode.app/Contents/Developer") does not exist`, run the following in Terminal to install the Xcode Command Line Tools:

`xcode-select --install`

If the Xcode Command Line Tools are installed and you continue to get the above error, run the following:

`sudo xcode-select --reset`

### Optional: Install a GUI Git/GitHub client:

* [GitKraken](https://www.gitkraken.com/) 
* [GitUp](http://gitup.co/)
* [GitHub Desktop](https://desktop.github.com/)