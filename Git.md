# Git workflow

## Create a git project
Set up all tools Git needs to begin tracking changes:
```
git init
```
## Staging Area
Add a file to the staging area (where changes will be tracked):
```
git add filename
```
Commit multiple files
```
git add filname1 filename2
```

## Changes in working area
If you make changes in the working area (source file) you can then compare it with staging area:
```
git diff filename
```
(press q to exit diff mode)

## Commit
Stores changes from the staging area in the repository
See if there have been changes waiting for a commit:
```
git status
```
Enter a commit message:
```
git commit -m "this and that added"
```
## See earlier versions
Commits are stored chronologically
```
git log
```

# Backtrack
## Undo changes in commit area
The most recently made commit is the HEAD commit:
```
git show HEAD
```
Restore to the point before that commit:
```
git checkout HEAD filename
```
## Undo changes in staging area
Reset it to the HEAD commit:
```
git reset HEAD filename
```
## Reset to a certain commit
```
git reset first7Characters
```
