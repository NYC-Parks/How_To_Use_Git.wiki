## Remove the History of a Folder
`git filter-branch --force --index-filter \ "git rm --cached --ignore-unmatch develop" \--prune-empty --tag-name-filter cat -- --all`

## Remove the History of a File or Folder
Search the history for the folder and or file and remove each piece of history:

`git filter-branch -f --index-filter 'git rm -r --cached --ignore-unmatch Folder/File.type' HEAD`

## Push the history removal to the remote, use FORCE

`git push --force origin master`