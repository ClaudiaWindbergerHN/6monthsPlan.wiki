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
## Changes in working area
If you make changes in the working area (source file) you can then compare it with staging area:
```
git diff filename
```
(press q to exit diff mode)

## Commit
Stores changes from the staging area in the repository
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
Undo changes

