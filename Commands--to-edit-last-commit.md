# Commands to modify last commit

## Change author of last commit
As the author, do:
```
git commit --amend --no-edit --reset-author
```

## Remove last commit
You can try using the following commands:

`git reset --soft Head^`

Then force this commit to the remote:

`git push -f origin main`