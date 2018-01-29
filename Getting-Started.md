This page contains information for new contributors to the Angular doc who need instructions on how to set up their work environment. 

JF 01/16/18: We need to figure out how to better integrate the public information with ESI-specific details, doc-specific details, and other notes that help those of us who are new and may need more details than what is in the public information. We need to do this in a way that doesn't duplicate key details in the public information. Public includes: [Contributing to Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md), [Building and Testing Angular](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md)

You need the following environment setup to work on the Angular docs: 

1. [Set up GitHub account](https://github.com/ExpertSupport/doc-workflow/wiki/Set-up-your-GitHub-account)
1. [Set up GitHub and Git](https://github.com/ExpertSupport/doc-workflow/wiki/Set-up-GitHub-and-Git)
1. Set up yarn and npm
1. Set up Angular.io. repo setup.

# Set up your GitHub account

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


# Set up GitHub and Tools

Follow the instructions below to set up GitHub and associated tools required to contribute to Angular docs.

## Install git
* [Git](https://git-scm.com/). This is a local install that allows you to create and maintain git projects.

#### 2FA Authentication setup 
Google now requires 2-factor authentication (2FA) to be members of the Angular. 
Go to [github in your browser](https://github.com/angular/angular) and follow instructions on the github article [Configuring two-factor authentication via text message](https://help.github.com/articles/configuring-two-factor-authentication-via-text-message) to set 2FA for your github account.

#### Generate an API key
[Generate a GitHub API key](https://github.com/settings/tokens) under “Personal Access Tokens”. You will need this for the Git command line. Leave the scopes unchanged.
When you do a git push for the first time after setting up 2FA, you will be asked for a password. Use the token generated above for the password. 

#### Optional: Install a GUI Git/GitHub client:

* [GitKraken](https://www.gitkraken.com/) 
* [GitUp](http://gitup.co/)
* [GitHub Desktop](https://desktop.github.com/)

### Install Visual Studio Code 
* Go to https://code.visualstudio.com/. 
* Download and install VSCode. 
* Put it in your Dock.

#### Configure the PATH variable so you can invoke VSCode from the terminal
* (mac) Go to https://code.visualstudio.com/docs/setup/mac

### Install node and npm

Node.js is a Javascript interpreter. It enables you to run JS programs locally on your workstation. 

`npm` is the Node Package Manager. It enables easy installation of pre-packaged programs. In particular, it is used to install the dependencies for your local copy of Angular.

* Go to [the npm installation page](https://www.npmjs.com/get-npm?utm_source=house&utm_medium=homepage&utm_campaign=free%20orgs&utm_term=Install%20npm)
* Follow the directions on that page.
npm is distributed with Node.js, that means when you download Node.js, you automatically get npm installed on your computer.

### Check that you have node and npm installed
Test npm and node installation by running ```npm -v``` and ```node -v```. 

#### (Mac only) Install HomeBrew

[Homebrew](https://brew.sh/) is a package manager for MacOS. It enables simple installation of other software. 

1. In Terminal, `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install Yarn

[Yarn](https://yarnpkg.com/en/) is a package manager that runs scripts defined in `package.json` file. With Yarn watching your files, you can edit in Markdown and immediately see the result in your browser. The [Yarn installation page](https://yarnpkg.com/lang/en/docs/install/) contains more info, including the instructions for installation on other operating systems.

You can install Yarn through the Homebrew package manager. 

* (Mac) In Terminal enter the following command, `brew install yarn`
This will also install Node.js if it is not already installed. If you have already installed Node.js, exlude installing Node.js by running `brew install yarn --without-node`

Note: You can also install Yarn through the [npm package manager](https://www.npmjs.com/).
Once you have npm installed you can run `npm install --global yarn` to install yarn via npm.
 *Installation of Yarn via npm is generally not recommended.*

### Configure your Finder/Explorer to show hidden files

You probably will want to customize various settings in your environment. Many such settings are in hidden files. By default, the Mac does not show hidden files.

* (Mac) In terminal enter the following command, `defaults write com.apple.finder AppleShowAllFiles YES` and press enter. You might need to restart Finder with the follow up command `killall Finder`.

### Configure a terminal editor, and your email address

You will need a terminal editor for various git tasks such as squashing multiple commits into one or changing a commit message.

vim is the default editor. Alternatively, you can use Nano. It includes the basic editing commands on the screen in case you forget them.

emacs is also an option. 

You can use any editor you like, including non-terminal ones like Visual Studio Code [Integrated Terminal](https://code.visualstudio.com/docs/editor/integrated-terminal) or Sublime Text. A terminal editor is easy because you stay in the same window.

1. (Mac) Edit `.gitconfig` in your home directory with the following:

```
[user]
    email = name@host.com
    name = Your Name
[core]
    editor = nano
```

### `sudo` and `EACCESS` errors

On a mac, `sudo` is a way to make your OS execute a command when you don't technically have permissions to do it (though you do have to have permissions to use the `sudo` command). If you find yourself having to use it frequently, you should consider making some changes because later on down the road, it can potentially cause problems. if you keep getting `EACCES` errors, follow the instructions in [Fixing npm permissions](https://docs.npmjs.com/getting-started/fixing-npm-permissions) doc at the `npm` site to fix the error.

You shouldn't have to use `sudo` for anything with the Angular repo, so even if you get one of these errors, go do this fix.
For setting up the GitHub and tools required, see the [Required Installations and Configurations](installations.md) doc.

You also need a foundation in the tools to work on the Angular docs. To learn more about the tools used to develop Angular docs, see [Learning tasks](https://github.com/ExpertSupport/doc-workflow/blob/master/learning-tasks.md).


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

