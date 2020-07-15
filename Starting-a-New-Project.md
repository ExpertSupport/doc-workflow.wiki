The lesson assumes that you have already cloned your fork of angular/angular repo and you are assigned an open issue.

### Step 1. Do your [daily startup](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Startup).
### Step 2. Create a feature branch.

* In Terminal: Change to the master directory first, before creating a new branch:

``` sh 
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'upstream/master'.
$ git checkout -b name-of-your-new-branch
```

> Relevant git commands
> - [git-checkout](https://git-scm.com/docs/git-checkout)

### Step 3. Perform your [daily work](https://github.com/ExpertSupport/doc-workflow/wiki/Daily-Work).

This includes:

1. Creating/editing and saving `.md` files. 
2. Reviewing the contents in `localhost:4200` to make sure it appears as you expect.
3. Making the first commit. Be sure to create a proper commit message.
4. Pushing your work up to GitHub for the first time.

### Step 4. Create a PR and link it with the issue number.

1. Go to your repo on GitHub.
1. Click the `New Pull Request` button. There are several routes to creating a PR. This button is one. Another is in the branches tab where there is a `New Pull Request` button. If you've just pushed up, you might also see a green `New Pull Request` button. Any of these will take you to the same place. 
1. For Angular, you will need to fill out the automatically generated form in the PR comments section. **Fill everything out to the best of your ability.** `Note from Denny: Let's add more etiquette suggestions for how to fill out the form.`
    * Make sure to fill in the issue number. This ensures that the issue gets linked to the PR once it is created.
    * If you are planning to work on a PR for some time, add [WIP] prefix in title/description as shown below:
 ![WIP-title](https://github.com/ExpertSupport/doc-workflow/blob/master/img/wip-img.png)
1. click “Create pull request”. 
### Step 6. Review the PR to make sure that all the details are shown as expected.
### Step 7. [Continue to work on your project](https://github.com/ExpertSupport/doc-workflow/wiki/Iterating-on-a-project) until the issue is marked for merge.