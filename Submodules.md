# This page serves as a reference for common commands used when submodules are added to any project. IPM_Shared_Code_public is used as an example.

## [Some background on submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 

### Example: [IPM_Shared_Code_public](https://github.com/NYCParks-data/IPM_Shared_Code_public) 

This repo is added as a submodule in many of IPM's projects. Setting it up this way allows us to update it in one place and have those changes propagate to all parent projects.

If you would like to contribute to IPM's shared code, please make changes within this repo and pull/push from/to [this remote](https://github.com/NYCParks-data/IPM_Shared_Code_public). To start, clone the repo as its own local project (**outside of any parent repo that will use IPM_Shared_Code_public as a submodule**):
```
git clone git@github.com:NYCParks-data/IPM_Shared_Code_public.git
```
Please remember to **create a new branch** while testing your changes. When you feel confident that your code is stable you can first merge the master branch into your own branch. If all goes well and all conflicts are resolved you can then merge your branch into master.

## How to add IPM_Shared_Code_public as a submodule to your project:

Go to the parent folder of your project:
```
cd /c/Projects/Your_Project
```
Add IPM_Shared_Code_public as a submodule:
```
git submodule add git@github.com:NYCParks-data/IPM_Shared_Code_public.git
```
Commit this change:
```
git commit -am 'added IPM_Shared_Code_public as a submodule'
```

Once a submodule has been successfully added to your parent project, you will want to keep track of all updates.
## How to update the local version of your submodule within any parent project:

Inside the **parent project folder**:
```
cd Projects/Your_Project
```
update your submodule:
```
git submodule update --remote IPM_Shared_Code_public
```

## Step 3: Import functions into your code 
Now that you have IPM_Shared_Code as a submodule inside your project repo, you can simply import the functions in its '*.py' files into your code. 

The module now exists as a 'sister' folder to develop/, deliver/, and your other working directories.  In order to be able to actually use the functions within IPM_Shared_Code we need to redirect our import statement to the parent directory. Here's an example:
```
import sys
sys.path.append('..') ## <-- THIS IS THE PART THAT TELLS IT TO LOOK IN THE PARENT DIRECTORY
from IPM_Shared_Code.Python.geo_functions import read_geosql
```
Notice the structure of the IPM_Shared_Code repo and how it reflected int he import statement above.  Currently there is a Python/ folder (we can add e.g., an R/ folder next to it) and within Python/ there is a file called 'geo_functions.py'.  You can open it in your favorite editor to get a sense of its structure but basically it is a collection of functions and their dependencies (currently, just 'read_mssql'). We can add other '.py' files that will contain other functions and import them in the same way.

Also notice there is an (empty) '\_\_init\_\_.py' file at each level of IPM_Shared_Code.  These are special files that tell python to treat these directories as packages. Don't worry too much about them, just take note that if you create other folders and subfolders you will need to create these files there too.


Note that **you might need to launch a new instance (from a new anaconda prompt)** to see any upstream changes take effect.

# Cloning repos that already have submodules: 
## If you clone a repo with a submodule, you will need the `--recursive` tag:
```
git clone git@github.com:NYC-Parks/POPtoolPROD.git --recursive
```

## If you've already cloned the repo with a submodule but forgot the `--recursive` tag you can fetch the submodule after the fact with:
```
 git submodule update --init
```
## If that didn't work, you may need to update git:
```
git update-git-for-windows
```
# Removing a submodule:
## Steps to remove a submodule from a repo:
```
git submodule deinit <path_to_submodule>
git rm <path_to_submodule>
git commit-m "Removed submodule "
rm -rf .git/modules/<path_to_submodule>
```

## A very nice feature
Once you've successfully imported your function into your code you can get information about it without leaving your jupyter notebook (or your script). If you are in jupyter, just type 
```
read_mssql
```
in a cell and press
```
Shift + Tab
```
inside that cell and you will see some basic info about the function (e.g., the parameters it takes and any default values that are set). If you'd like to read the Docstring (which is inside the definition of your function in e.g., geo_functions.py) just maximize the little window that pops up and you'll have all the details of the function you are about to use without having to find that file, open it, etc.  Keep this in mind when you are writing your functions! Make the Docstring as descriptive as possible, provide datatypes for all input parameters and an example of how the function is called.

