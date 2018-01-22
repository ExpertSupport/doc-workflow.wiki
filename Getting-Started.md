This page contains information for new contributors to the Angular doc who need instructions on how to set up their work environment. 

JF 01/16/18: We need to figure out how to better integrate the public information with ESI-specific details, doc-specific details, and other notes that help those of us who are new and may need more details than what is in the public information. We need to do this in a way that doesn't duplicate key details in the public information. Public includes: [Contributing to Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md), [Building and Testing Angular](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md)

# Setting Up Your Work Environment
 
You need the following environment setup to work on the Angular docs:

* Github and tools setup.
* Angular.io. repo setup.

## GitHub and Tools Setup

Follow the instructions below to set up GitHub and associated tools required to contribute to Angular docs.

### Create an account at GitHub
* Go to https://github.com/. 
* If you have an account, log in. If you don't have an account, create one and log in.

### Install git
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

You can use any editor you like, including non-terminal ones like Visual Studio Code or Sublime Text. A terminal editor is easy because you stay in the same window.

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
1. `yarn`
    <pre>Sometimes when you run Yarn, it will throw an error similar to the following:
     
     Validating package.json... 
      error angular-srcs@5.2.0: The engine "yarn" is incompatible with this module. 
      Expected version ">=1.3.2 <2.0.0".
      error Found incompatible module

     This means that Yarn install is looking for a Yarn version range specified 
     in the package.json file. 
     Run `brew upgrade yarn` to fix this error.
    </pre>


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

