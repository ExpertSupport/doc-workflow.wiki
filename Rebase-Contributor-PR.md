Contributors who submit pull requests sometimes need their pull request to be updated to conform to the commit guidelines. Whether their commit message is slightly off, or they need to rebase their commits, contributors are more prone to open a PR and leave it, rather than see it through. That doesn't mean their PR doesn't need to be merged though. These instructions will show you how to check out a contributors' pull request to amend their commits or rebase their branch onto latest.

## Rebase using a script

**Note:** You need a git alias setup for `git co` that maps to `git checkout` for the script to work correctly. This only needs to be done once on your machine.

```sh
git config --global alias.co checkout
```

From the command line at the root of your angular folder, run the script below with the branch name and PR number. The script fetches the branch from the user's repo, and rebases it against your `upstream/master`.

```sh
./scripts/github/rebase-pr master PR_NUMBER
```

## Manually rebasing a Contributor PR

1. Find the username and branch name of the contributor's PR.
 - Under the title of the PR, the branch is after the "from" text. For example, if the text is "brandonroberts:patch-2", the GitHub username is "brandonroberts" and "patch-2" is the branch name.
2. Fetch the branch from the user's GitHub repository.
 - `git fetch git@github.com:GITHUB_USERNAME/angular.git BRANCH_NAME`
3. When the branch is fetched, it is assigned the FETCH_HEAD name as you're putting the repo into a state without a checked out branch, also known as a detached state. Checkout the fetched branch using FETCH_HEAD as the branch name.
 - `git checkout FETCH_HEAD`
4. Rebase the branch on the upstream/master branch.
 - `git rebase upstream/master`
5. Force push the branch back to the contributors repository.
 - `git push --force git@github.com:GITHUB_USERNAME/angular.git BRANCH_NAME`

