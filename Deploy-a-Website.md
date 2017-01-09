# Host with GitHub

## Create repo with following naming
```command
project.github.io
```

## Navigate to project folder and activate Git
```
git init
```

## Show git which repo you want to store the project
```
git remote add origin https://github.com/your-user-name/project.github.io.git
```
The remote is the URL of the repo that will store your site's contents.
The origin is an alias for the remote. This means that instead of having to always type the lengthy remote URL over and over again, you can simply refer to it as origin later on.

Check if it has been successfully added
```
git remote -v
```

## Choose what files you want to add and commit
```
git add .
```
Adds all of the files

```
git commit -m "Save my work"
```

## Push files to your repo
```
git push -u origin master
```
