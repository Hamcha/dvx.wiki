Pun intended.

## Always pull with rebasing
    git config --global branch.autosetuprebase always

## Always merge with fast forward

##### Disable merge commits
    git config --global merge.ff only

##### Merging pull requests
    git checkout -b <branch>
    git pull <remote> <branch>
    [IF NEEDED] git rebase master
    git checkout master
    git merge <branch>