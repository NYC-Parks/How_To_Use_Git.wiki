## [Some background on submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 

### Example: [IPM_Shared_Code](https://github.com/NYC-Parks/IPM_Shared_Code) 

This repo is added as a submodule in many of IPM's projects. Setting it up this way allows us to update code shared by multiple repos in one place and have those changes propagate to all parent projects.

If you would like to contribute to IPM's shared code, please make changes within this repo and pull/push from/to [this remote](https://github.com/NYC-Parks/IPM_Shared_Code). To start, clone the repo as its own local project **outside of any parent repo that will use IPM_Shared_Code as a submodule**:
```
git clone git@github.com:NYC-Parks/IPM_Shared_Code.git
```
Please remember to **create a new branch** while testing your changes. When you feel confident that your code is stable you can first merge the master branch into your own branch. If all goes well and all conflicts are resolved you can then merge your branch into master. We will use pull requests for changes made by members outside of IPM.

## How to add IPM_Shared_Code as a submodule to your project:

Go to the parent folder of your project:
```
cd /c/Projects/Your_Project
```
Add IPM_Shared_Code as a submodule:
```
git submodule add git@github.com:NYC-Parks/IPM_Shared_Code.git
```
Commit this change:
```
git commit -m 'added IPM_Shared_Code as a submodule'
```
Notice, that after adding a submodule to your repo you now have a file called .gitmodules (in the top level of the parent directory) that stores all the submodule information. A repository can have multiple submodules and the information for each is stored in this single file.

Once a submodule has been successfully added to your parent project, you will want to keep track of all updates.
## How to update the local version of your submodule within any parent project *to use the latest commit on the default branch of the submodule repo*:

Inside the **parent project folder**:
```
cd Projects/Your_Project
```
update your submodule:
```
git submodule update --remote IPM_Shared_Code
```

## How to update the local version of your submodule within any parent project *to use the latest commit on the default branch of the parent project*:

Inside the **parent project folder**:
```
cd Projects/Your_Project
```
update your submodule to latest commit in remote parent project:
```
git submodule update --remote --recursive
```

## How to update the local version of your submodule within any parent project *to use the latest commit on the default branch of the parent project AND ALSO PULL CHANGES TO THE PARENT PROJECT*:

Inside the **parent project folder**:
```
cd Projects/Your_Project
```
pull latest changes to parent project including the submodule (this will point to the latest submodule commit in parent project):
```
git pull --recurse-submodule
```

For more details see [this stackoverflow question](https://stackoverflow.com/questions/75104243/git-submodule-update-remote-vs-git-pull-recurse-submodule-vs-git-submod)

## How to clone repos that already have submodules: 

**You will need the `--recursive` tag:**
```
git clone git@github.com:NYC-Parks/<some_repo_w_submodule.git> --recursive
```

If you've already cloned the repo with a submodule but **forgot the `--recursive` tag** you can fetch the submodule after the fact with:
```
 git submodule update --init
```
If that didn't work, you may need to update git:
```
git update-git-for-windows
```
## How to repoint a submodule to a new remote url:

Edit the .gitmodule file to have the correct url, e.g.:
```
[submodule "IPM_Shared_Code"]
        path = IPM_Shared_Code
        url = git@github.com:NYC-Parks/IPM_Shared_Code.git
```
Activate this change by running:
```
 git submodule sync --recursive
```

## How to remove a submodule:
Follow these steps:
```
git submodule deinit <path_to_submodule>
git rm <path_to_submodule>
git commit-m "Removed submodule "
rm -rf .git/modules/<path_to_submodule>
```

## How to import functions from code within the submodule into code within your parent project: 
Now that you have IPM_Shared_Code_public as a submodule inside your project repo, you can simply import the functions in its '*.py' files into your code. For example:

```
import sys
sys.path.append('..') ## <-- THIS IS THE PART THAT TELLS IT TO LOOK IN THE PARENT DIRECTORY
from IPM_Shared_Code.Python.geo_functions import read_geosql
```




## A very nice feature
Once you've successfully imported your function into your code you can get information about it without leaving your jupyter notebook (or your script). If you are in jupyter, just type 
```
read_geosql
```
in a cell and press
```
Shift + Tab
```
inside that cell and you will see some basic info about the function (e.g., the parameters it takes and any default values that are set). If you'd like to read the Docstring (which is inside the definition of your function in e.g., geo_functions.py) just maximize the little window that pops up and you'll have all the details of the function you are about to use without having to find that file, open it, etc.  Keep this in mind when you are writing your functions! Make the Docstring as descriptive as possible, provide datatypes for all input parameters and an example of how the function is called.

