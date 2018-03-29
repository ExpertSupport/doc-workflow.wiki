# Troubleshooting commits

## Problem: Unrelated commits appear on my PR

Sometimes commits appear on your PR that are from other people and are unrelated to your work. 

The following example assumes these are your origin and upstream:

`origin    git@github.com:jenniferfell/angular.git (fetch)`
`origin    git@github.com:jenniferfell/angular.git (push)`
`upstream    git@github.com:angular/angular.git (fetch)`
`upstream    git@github.com:angular/angular.git (push)`

It assumes the branch you have associated with the problem PR is `jfell-v6-ng-new-changes`.

To remove the extranenous commits: 

`git checkout master`

`git remote -v `

`git branch --set-upstream-to=upstream/master`

`git pull`

`git checkout jfell-v6-ng-new-changes`

`git rebase master`

`git push --force-with-lease`

Now go back to your PR in github. You should see the extraneous commits removed. 
