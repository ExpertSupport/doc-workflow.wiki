You need to set up the following tools for working on Angular docs:

* Visual Studio Code
* Node
* HomeBrew (Mac only)
* Yarn

## Install Visual Studio Code (VSC)

VSC is the preferred editor for Angular doc development. 

To install VSC:

* Go to https://code.visualstudio.com/. 
* Download and install VSCode. 
* Put it in your Dock.

#### Configure the PATH variable so you can invoke VSCode from the terminal
* (mac) Go to https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line

## Install node

Node.js is a Javascript interpreter. It enables you to run JS programs locally on your workstation. 
To install Node.js: 
* Go to the [Node.js installation page](https://nodejs.org/en/download/), download the pre-built installer for your platform.
* Follow the installation instructions.

### Check that you have node installed
Test node installation by running ```node -v```. 

## (Mac only) Install HomeBrew

[Homebrew](https://brew.sh/) is a package manager for MacOS. It enables simple installation of other software. 

1. In Terminal, `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

## Install Yarn

[Yarn](https://yarnpkg.com/en/) is a package manager that runs scripts defined in `package.json` file. With Yarn watching your files, you can edit in Markdown and immediately see the result in your browser. The [Yarn installation page](https://yarnpkg.com/lang/en/docs/install/) contains more info, including the instructions for installation on other operating systems.

You can install Yarn through the Homebrew package manager. 

* (Mac) In Terminal enter the following command, `brew install yarn`
This will also install Node.js if it is not already installed. If you have already installed Node.js, exlude installing Node.js by running `brew install yarn --without-node`

Note: You can also install Yarn through the [npm package manager](https://www.npmjs.com/).
Once you have npm installed you can run `npm install --global yarn` to install yarn via npm.
 *Installation of Yarn via npm is generally not recommended.*

* (Windows) Go to [yarn installation page](https://yarnpkg.com/lang/en/docs/install/#windows-tab) and follow the installation instructions on that page.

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