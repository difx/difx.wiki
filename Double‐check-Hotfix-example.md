# Hotfix Example

In the zoom, we walked through the process with a trivial (comment) change to install-difx.  I've added a few more commands to show some of the things you can do if you are paranoid (which I am).  Note that there are MANY ways to do things in git and there are often shortcuts.  This example is perhaps a bit verbose, but some of us are learning....

Here I use hotfix-install-difx as the branch name.  hotfix/install-difx is perhaps a more proper choice.   Since this branch disappears in any case, the choice of name serves only to inform anyone doing a pull or looking at the branches page in github.  Some of the other standard name prefixes (e.g. release/... or feature/...) should be used for branches that will live for more than a few minutes....

## first fix main

* create a temporary hotfix branch from main

`   git checkout main                      # to branch from it`

`   git pull                               # to be up to date`

`   git checkout -b hotfix-install-difx    # create & switch to it`

* fix things on this temporary hotfix branch

`   vi install-difx                        # make changes`

`   git status -s                          # should see a red 'M'`

`   git diff main --name-only              # verify you only changed the one file` 

* add the changes, commit them and push the hotfix branch to github

`   git add install-difx`

`   git status -s                          # should see a green 'M'

`   git commit                             # provide a useful message`

* create a pull request to merge it to main

`   git push --set-upstream origin hotfix-install-difx`

`   git push                               # now github has this branch`

We are protecting main with PRs, but developers should have the power to accept the PR and then github will merge it.  You should see some indication that the impending merge has no conflicts but if it does, you will need to fix the hotfix branch.

* merge the hotfix branch to main

This requires clicking on github to (1) create the PR, (2) accept the PR and (3) that you want to merge it.

`   git checkout main                      # switch to main`

`   git pull                               # be sure you are up to date`

`   git diff --name-only hotfix-install-difx  # verify that the merge worked`

## next fix dev

The next steps depend on what you did and why.  To avoid merge conflicts in the future, you need to merge the hotfix back onto 'dev'.  However, doing that may wipe out new features or development that you want to keep on 'dev'.  I usually chicken out and copies the files being changed to someplace safe, or if it is just a few edits, make a note of them.  Thus:

* optionally, save what need

`   git checkout dev                       # now working on dev`

    cp -rip ... or tar zcf ... &c or other stone-age methods or

`   git checkout -b temporary-save-branch  # something local to delete after reconciliation`

`   git checkout dev

* merge the hotfix branch to dev

`   git merge hotfix-install-difx          # apply the hotfix changes`

* optionally, restore dev to where you want it

    cp -rip ... or tar xf ... & or pull the changes in from your temp branch

`   git checkout temporary-save-branch -- files or dirs`

`   (git help checkout                     # for more details and options)`

* push dev to github

`   git push                               # share the dev updates`

* cleanup:

`   git branch -d temporary-save-branch    # unless you want it for something`

`   git branch -d hotfix-install-difx      # we no longer need it`

`   git push origin --delete hotfix-install-difx`

You can also go to github and click the trash icon in the listing of branches.

# Help on differences

## SVN and GIT

`git diff` is the standard tool for differencing things within GIT, and as with many git commands there is help (`git help diff`) that tells you more than you want to know.  However, in this case, the differences are not between 'dev' and 'main' but against SVN.

Thus you will want variations on these.

`diff <svn-trunk>/file-in-question <git-main>/file-in-question`

`diff <svn-master>/file-in-question <git-main>/file-in-question`

Since I use vi(m), vimdiff is a useful tool and there are many others.

## Within GIT

`git diff --name-only ....` is a very useful way to get the overview of what is different between things.  I won't replicate the help here.


