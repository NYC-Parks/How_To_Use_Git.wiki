When I find myself in times of trouble filter branch comes to me. If you've inadvertently added private information or data to a repository and you need to wipe the history of a file or folder you can use the following commands. Remember to replace FOLDER, FILE and TYPE with the one your trying to to remove.

## Remove the History of a Folder
`git filter-branch --force --index-filter \ "git rm --cached --ignore-unmatch FOLDER" \--prune-empty --tag-name-filter cat -- --all`

## Remove the History of a File or Folder
Search the history for the folder and or file and remove each piece of history:

`git filter-branch -f --index-filter 'git rm -r --cached --ignore-unmatch FOLDER/FILE.TYPE' HEAD`

## Push the history removal to the remote, use FORCE

`git push --force origin main`