## Remove the History of a File or Folder
git filter-branch -f --index-filter 'git rm -r --cached --ignore-unmatch Folder/File.type' HEAD