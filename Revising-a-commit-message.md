There are rules for commit messages, not all of which we know about yet. So we might get a message from a bot or a person requesting you to revise a commit message.

The process is pretty simple.

1. Open Terminal.

1. Make sure you're on the right branch. That is, the branch on which you did the commit.

1. Enter `git commit --amend`  This will put you into the same editor you use for squashing.

1. Edit the commit message to change the message on the top line, save, and quit.

Note: You have just changed history in git. When you push to GitHub, you must force it. 

1. Enter `git push -f`

1. Check the PR on GitHub (Commits tab) to make confirm that the right thing happened.


For more information, see (Changing a commit message)[https://help.github.com/articles/changing-a-commit-message/] in the GitHub help.
