The Angular team uses commit messages as a permanent and public record of all changes made to the code and docs. Commit messages are included in the public change log. To make commit messages consistent and easy for the community to understand, the Angular team has established [guidelines for commit messages](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit). 

If your PR has a commit message that does not meet the guidelines, the CI tests will fail.

```
ci/angular: merge status — Status "ci/circleci: lint" is failing
ci/circleci: lint — Your tests failed on CircleCI
```

You might also get a message from a bot or Angular reviewer asking you to change your commit message. 

To change the most recent commit message: 

1. Open Terminal.

1. Make sure you're on the right branch. That is, the branch on which you did the commit.

1. Enter `git commit --amend`  This will put you into the same editor you use for [squashing](Squashing-Commits).

1. Edit the commit message to change the message on the top line, save, and quit. Tip: You can use https://www.lettercount.com/ to make sure your message is less than 100 characters. 

Note: You have just changed history in git. When you push to GitHub, you must force it. 

1. Enter `git push --force`

1. Check the PR on GitHub (Commits tab) to make confirm that the right thing happened.


For information about changing older commit messages, see [Changing a commit message](https://help.github.com/articles/changing-a-commit-message/) in the GitHub help.
