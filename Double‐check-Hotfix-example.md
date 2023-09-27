# Hotfix Example

* 1.     create a temporary hotfix branch from main
* 1.     fix things on this temporary hotfix branch
* 1.     add the changes, commit them and push the hotfix branch to github
* 1.     create a pull request to merge it to main
         we are protecting main with PRs, but
         developers should have the power to accept the PR and github will merge it
         you should see some indication that the impending merge has no conflicts
         but if it does, you need to fix the hotfix branch
* 1.     merge the hotfix branch to main

The next steps depend on what you did and why.  To avoid merge conflicts in the future, you need to merge the hotfix back onto 'dev'.  However, doing that may wipe out new features or development that you want to keep on 'dev'.  I usually chicken out and copies the files being changed to someplace safe, or if it is just a few edits, make a note of them.  Thus:

    optionally, save what need
    merge the hotfix branch to dev
    optionally, restore dev to where you want it
    push dev to github
    delete the hotfix branch locally
    delete the hotfix branch at github.
