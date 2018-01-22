
To clean your commit history when you are done with your changes, squash them to a single commit.

To squash the last N commits into one, do the following:

### Step 1. Run the rebase command.

```sh
git rebase -i HEAD~N
```
This will open up a text editor with a file that lists all the commits in your branch. 

![squash-list](https://github.com/ExpertSupport/doc-workflow/blob/master/img/squash1.png)

### Step 2. From the list of commits displayed, for every line except the first, replace the word ```pick``` with the word ```fixup``` (f). It will end up looking like this:

![fix](https://github.com/ExpertSupport/doc-workflow/blob/master/img/nano2.png)

 ### Step 3. Save and quit the editor. 

 4. Push your changes to remote.

**Note**: If you've already pushed commits to GitHub, and then squash them locally, you will have to force the push to your branch. 

```sh
$ git push origin branch-name --force-with-lease
```
