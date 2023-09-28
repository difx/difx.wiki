# Gitflow Workflow for DiFX

DiFX using the gitflow workflow. Gitflow is a legacy Git workflow that was originally a disruptive and novel strategy for managing Git branches, and DiFX repo will hold two main branches with an infinite lifetime name **main** and **dev**.

In the git flow workflow, there are fivee different branch types:

1. main : contain production-ready code, can be tagged at various commits in order to signify different versions or releases of the code, and other branches will be merged into the main branch after they have been sufficiendly vetted and tested
2. dev : contain pre-production code with newly developed features which are in process of being tested
3. feature : most command type, we should start a feature branch off the **dev** branch, and then merge changes back into dev branch when the features is completed and properly reviewed
4. release : pareparing new production releases. Typically, the work being performed on release branches concerns finishing touches and minor bugs specific to releasing new code, with code that should be addressed separately from the main develop branch. And remember large new features is strictly prohibited.
5. hotfix : used to quickly address necessary changes in your **main** branch. The base of the hotfix branch should be your main branch and should be merged back into both the **main** and **dev** branches. Merging the changes from your hotfix branch back into the develop branch is critical to ensure the fix persists the next time the main branch is released.



## feature branch

The feature branch off from `dev` , must merge back into `dev`. 

Here is an example using feature branch:

```bash
# Switched to a new branch name "feature--xxx"
$ git checkout -b feature-xxx dev
# coding
$ git commit -m 'what you have done'

# Checkout the 'dev' branch
$ git checkout dev
$ git merge --no-ff feature-xxx
  Merge made by the 'ort' strategy
  ......
# Delete the feature branch after merge
$ git branch --delete feature-xxx
$ git push origin dev
```



## release branch

The release branch off from `dev` , must merge back into `dev` and `main`.

```bash  
# Create the release branch
$ git checkout -b release-x.x.x dev
 Switched to a new branch 'release-x.x.x'

# Coding for bumped version x.x.x
$ .....

$ git commit -am 'Bumped version to x.x.x'

# Finishing a release branch
$ git checkout main
  Switch to branch 'main'
$ git merge --no-ff release-x.x.x
  Merge made by recursive.
$ git push origin main
$ git tag -a x.x.x
$ git push origin main --tags

# Merge backto dev branch
$ git checkout dev
  Swtich to branch 'dev'
$ git merge --no-ff release-x.x.x
  Merge made by recurive
  ......
# fix merge conflict
$ git push origin dev

# delete the release-branch
$ git branch --delete release-x.x.x
```



## hotfix branch

The hot fix branch off from `main` , must merge back into `dev` and `main`.

Assuming now the main version is `x.x.x`, remember to bump the version number, maybe `x.x.x.y`

```bash
$ git checkout -b hotfix-x.x.x.x main
  Switch to a new branch 'hotfix-x.x.x.y'
# bump version to x.x.x.y
# coding ....
$ git commit -am 'bumped version to x.x.x.y'
# coding ....
# fix bug
$ git commit -m 'fixed what problem'


# Finishing a hotfix branch
$ git checkout main
  Switch to branch 'main'
$ git merge --no-ff hotfix-x.x.x.y
  Merge made by recursive.
$ git push origin main
$ git tag -a x.x.x.y
$ git push origin main --tags

# Merge back to dev branch
$ git checkout dev
  Swtich to branch 'dev'
$ git merge --no-ff hotfix-x.x.x.y
  Merge made by recurive
  ......
# fix merge conflict
$ git push origin dev

# delete the hotfix-branch
$ git branch --delete hotfix-x.x.x.y
```

You can find a detailed example from here [[Double‐check-Hotfix-example]].


## Create a PR using command line

We can also create a PR using command line except via github web.

Here are the steps:

1. Install the GitHub CLI if you don't already have it, please find details in https://cli.github.com/ . You can install it through https://github.com/cli/cli#installation. 
2. Authenticate to GitHub: `gh auth login`
3. Create the pull request: `gh pr create --title "My pull request" --body "Description of changes"`, this will open the pull request on GitHub using your current branch

So in our case, the full flow would be:

```
# ...make your changes 
# Follow the guide in ## hotfix branch section
git push --set-upstream origin hotfix-xxx

git push 

gh pr create --title "Update ChangeLog" --body "Log changes for xxx update"
```