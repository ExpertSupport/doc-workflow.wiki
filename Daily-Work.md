## Daily Work - Creating/Editing Files

If you are starting a new project, make sure you have already created a feature branch to work on.
In terminal, type `git branch` to make sure that you are in the correct feature branch for the project you are working in.

### Step 1. Open VSC with files you want to work on

Quick version: In a Terminal window, `cd` to the directory you are working in, enter the command `code .` 
This opens all of the files in that directory.

Longer version: Open VSC from the Finder, navigate to the right folder, and open the files/folders you want. 

### Step 2. Edit files

You can create new files, edit files, delete files, etc. Save them as you work.

**If you are just starting on a project, do the steps below. Otherwise, go to Step 3**.

As a first step of starting on a new project, create a PR for the issue you are working on.

To do so, you need to make a change in a file so git sees there’s something to commit.

1. Open a file that needs to be modified as part of the project.
1. Near the top of the file, add a comment with the issue number. 

This will create a diff on the GitHub for you to create a PR.

### Step 3. Review and your work

1. Open browser (Chrome works best.)

1. Go to `localhost:4200`. Review that the contents are shown as expected.

1. (Optional but recommended) Check the status of your changes using `git status`.
   This will show you which files are untracked and/or which are staged. 

### Step 4. Stage your changes.

Stage your changes using `git add --all`. This will add the files you have changed to your local repository and stages it for commit.  

Note that `git add --all` only stages the files. It doesn’t add them to your repo.

### Step 5. Make a commit. Follow one of these steps:

#### First commit for a new branch:

When making the **first** commit for a new branch, commit your changes to the local repository using a proper commit message: 

```
git commit -m "docs: make corrections in thisfile.md

Make all the changes - everything that need editing, updating, 
and otherwise fabulous upgrades. Make sure you write a description 
of at least 100 characters."
```

As shown above, the commit message in entirely within quotes. It starts with a single short (less than 50 character) line that begins with `docs:` and summarizes the change. This is followed by a blank line (two returns), and then a more thorough description for the message body -- at least 100 characters. The text up to the first blank line in a commit message is treated as the commit title, and that title is used throughout Git.

For commit message guidelines, see [CONTRIBUTING.md](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit). 

This commits all of your changes in the current local branch and establishes the commit message that will persist and be recorded in the change log. 

#### Subsequent commits in a branch:

When making **subsequent** commits in a branch, commit your change using `git commit --fixup previouscommithashID`. Use `git log --oneline` to find the ID of your original commit.

Example, `git log --oneline` shows this:

`0ae9dd3e4 (HEAD -> jfell-navigation, origin/jfell-navigation) docs: navigation updates for CLI integration
cf095d982 (upstream/master, origin/master, master) docs: fix a typo (#26074) PR Close #26074`

To make a subsequent commit to `jfell-navigation`, use this command:

`git commit --fixup 0ae9dd3e4`

> Relevant git commands:
> - [git-status](https://git-scm.com/docs/git-status)
> - [git-add](https://git-scm.com/docs/git-add)
> - [git-commit](https://git-scm.com/docs/git-commit)


### Step 6. Repeat Steps 2, 3, 4, and 5 as many times as necessary.

### Step 7. Push your work up to GitHub </a>

When you're ready to quit for a while, push your changes up to GitHub. 
    
1. Push your changes to GitHub using `git push`.
    
    This pushes your changes to the corresponding branch on GitHub from where you cloned your repository. 

If you are pushing from your feature branch for the first time, your feature branch doesn't exist on GitHub yet and you will get an error message. The error message will contain the exact syntax for the push command you should use in such case. It will be similar to:  `git push --set-upstream origin name-of-your-branch`. 

> Relevant git commands:
> - [git-push](https://git-scm.com/docs/git-push)


