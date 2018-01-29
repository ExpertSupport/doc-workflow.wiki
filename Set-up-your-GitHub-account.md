

## Create a GitHub account

The first thing you need is a GitHub account to use for the Angular project. GitHub is used for source file management and collaboration. It's also used to track and address documentation defects and requests. 

You can use an existing GitHub account or create one for this project. We recommend creating a new one for this project, so that project visibility and history is not mixed with personal work or other client work. 

To create an account:
1. Go to https://github.com/. 
1. If already have an account, make sure that you are logged out of that account. If you are logged in, you'll see your profile image in the upper right corner. To log out, click the arrow next to your picture and choose Sign out. 
1. Follow the GitHub instructions to create a new account. Please choose an account name that is easy to associate with your real name, such as a combination of your first and last names (jenniferfell, dennypbrown, jbogarthyde).

## Set up your GitHub account profile

It's important to have a complete profile, so that others can easily recognize you, recognize your work, and contact you directly. 

1. Log into GitHub either via https://github.com or https://github.com/angular/angular. 
1. In the upper right corner, click the down arrow next to your picture. From the menu, choose Settings. 

![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)

1. Fill out your profile. Minimally include your full name and @ExpertSupport as the company. It's also good practice to include an email address, bio, and picture. 

![Account profile page](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-profile-01.png)

1. Click Update Profile to save your changes. 

## (Optional) Specify your preferring GitHub settings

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
1. In the upper right corner, click the down arrow next to your picture. From the menu, choose Settings.  

![Account Settings menu option](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-account-settings.png)

1. In the left navigation, select Developer settings. 
1. In the Developer settings window, in the left navigation, choose [Personal access tokens](https://github.com/settings/tokens).
1. Click Generate new token. 
1. Enter a description for the token, leave the scopes unchanged, scroll to the bottom of the page, and click Generate token. 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-new-token.png)

1. GitHub returns a new token. COPY this token to the clipboard and IMMEDIATELY paste it into and save it in a secure location (text file, Evernote file, wherever you can find it again when you need to enter it into Git at the command line). 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-token-confirm-copy.png)

If you ever need to regenerate your token, you can return to this settings page and click Edit. You cannot ever recover the original token. 

![Personal Access Token](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-token-list.png)

When you do a git push for the first time after setting up 2FA, you will be asked for a password. Use the token generated above for the password. 


## Become a member of the appropriate GitHub groups for Angular work

To ensure appropriate access to the Angular GitHub repo, your GitHub account must be added to the Expert Support and Angular groups. 

Contact Jennifer Fell or Kapunahele Wong to request access to Expert Support group. They will request access to the Angular group on your behalf. When you contact them, please provide your GitHub account name (such as @jenniferfell) and associated email address. 

After they confirm that your account has been added to those groups, verify your group membership by logging into GitHub, going to your account settings, and checking your Organization settings. 

![Account Settings Organization](https://github.com/ExpertSupport/doc-workflow/blob/master/img/setup-test-org-details.png)


> Related pages
