## Remove the History of a File or Folder
Search the history for the folder and or file and remove each piece of history:

`git filter-branch -f --index-filter 'git rm -r --cached --ignore-unmatch Folder/File.type' HEAD`

## Push the history removal to the remote

`git push --force origin master`