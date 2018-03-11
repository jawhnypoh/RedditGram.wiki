## How to use git

### To check what branch you're on and show all file changes

`git status`

### To see all branch names

`git branch`

### To tackle a new feature

1. make sure you are in master branch, update local by pulling from remote:

    `git checkout master`
    `git pull`

2. create a branch either in GitHub, or on command line, branch name: your_name/what_you_are_working_on

    `git checkout -b branchName`

    `git push origin branchName --force`

3. To push (first time)

    `git add .` or `git add -p`

    `git commit -m yourMessage`

    `git push origin yourBranch --forc`

4. To make a PR (pull request)
    
    Go to the GitHub page, refresh the page, and click "Compare & Pull Request" and finish the PR template to create the pull request. Make sure to put "ready to review" label if it is ready to be reviewed.

### When forgot to make a new branch

1. Follow the step 1 & 2 above, everything should be fine.

### When merge-conflict, or branch is behind on commits
1. Commit all changes in your current branch.

2. make sure you are in master branch, update local by pulling from remote:

    `git checkout master`
    `git pull`

3. rebase to merge master into your branch, and resolve conflict (make sure you are at your branch, not master)

    `git rebase -i master` (or you can use `git merge`, whichever you prefer)

Following is instructions for rebase:

4. The program should jump into a vim editor showing all commits ready to be rebased, type :q to quit the editor and the rebase should begin.

5. If any conflicts pops up, type `git status` to show which files have conflicts, resolve them, and type `git rebase --continue` to continue the rebase process. If you'd like to aboard the process, type `git rebase --abort`.

6. After done rebasing, type `git push origin yourBranchName --force` to force update the remote branch.