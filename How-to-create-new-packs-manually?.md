# How to manually create new packs with third party code?

These are the recommended steps to create packages and to recreate the repository for original code distributed as archives.

## Prerequisites

See [Prerequisites](/xpacks/xpacks.github.io-source/wiki/Prerequisites).

## Create the package

* with a browser, at GitHub, ([µOS++](https://github.com/micro-os-plus) or [xPacks](https://github.com/xpacks))
  * create a new repository
  * enter Description
  * select Public
  * with Initialize this repository with a README
  * click Create Repository
* in GitHub Settings, remove Wikis

## Add to SourceTree 

* with Finder, go to `micro-os-plus-iii-tree.git`, navigate down and create a new folder `XXX-xpack` (can be done directly in SourceTree)
* with SourceTree, Repository → Add Submodule, from GitHub URL to new folder

## Add to GitHub Desktop 

* with GitHub Desktop, Add → select folder `XXX-xpack`

## The project has a Git Repository

If the project has a Git repository, add it as origin and pull the `master` branch.

* with SourceTree, Repository → Repository Settings... → Add
  * Remote name: the project name (like lwIP)
  * URL: the Git URL

* add the following to `.gitignore`:
 
```
.DS_Store
.settings/
.yotta.json
Thumbs.db
build/
Debug/
Release/
test-*/
upload.tar.gz
yotta_modules/
yotta_targets/
```

* with SourceTree, pull the remote `master` branch as `master`
* push `master` to GitHub origin

## The project has not a Git repository

### Populate the `master` branch

To be prepared in case the project will have a Git repository in the future, create an empty `master` branch:

* with Eclipse, open the `XXX-xpack` folder, to edit files
* with Eclipse, edit `README.md`

```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```
* with Eclipse, create an `.gitignore` with the following content:
 
```
.DS_Store
.settings/
.yotta.json
Thumbs.db
build/
Debug/
Release/
test-*/
upload.tar.gz
yotta_modules/
yotta_targets/
```

* with GitHub Desktop, commit, with message **update master README**
* with GitHub Desktop, **Sync** (to push the `master` branch)

### Create the `originals` branch

If the project does not have a Git repository, recreate its history from existing archives; use a separate branch named `originals`.

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `originals`
* with Eclipse, in `originals`, create a new folder `scripts`
* with Eclipse, create `scripts/prepare.sh` (or copy from existing package); this script should download, filter and prepare the original branch

### Prepare the original files

* verify (update on subsequent runs) the VERSION definition in the script;
* with a Terminal, in the package folder, run the script 

```
bash scripts/prepare.sh
```
* with Eclipse, check the `README.md` (created by the script); if not ok, update the script and rerun;

### Commit the original files

* with GitHub Desktop, commit to the `originals` branch; use full **archive name** as commit message.

Iterate through all existing versions, in chronological order.

### Publish the `originals` branch

* with GitHub Desktop, select `originals` and click **Publish**, to push commits

## Create `xpack` & customise package

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `xpack` and switch to it
* with Eclipse, **File** → **New** → **C/C++ Project** 
  * Project name: XXX-xpack
  * Disable Use default location
  * select `XXX-xpack` folder
  * Next
  * Finish
* with GitHub Desktop, commit to `xpack` using **make Eclipse project** as message

## Merge the oldest original version

* with SourceTree, on `xpack`, merge the first commit of interest (from the `master` or `originals` branch)
* resolve conflicts, if necessary
* commit to `xpack`
* add `xpack.json` (copy from another project and edit)
* add LICENSE.txt (or .pdf), if needed (use `LicenseRef-LICENSE.txt`)
* with Eclipse, edit the `.xpack_gitignore` to add

```
.DS_Store
.cproject
.project
.settings/
.yotta.json
Debug/
Release/
test-*/
NOTICE.md
Thumbs.db
build/
upload.tar.gz
yotta_modules/
yotta_targets/
```

* add `.xcdl.json` (copy from another project and edit)
* update main NOTES.md with changes & other details
* run the xcdl scripts to prepare yotta

```
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-module
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-readme
```

* with GitHub Desktop, commit to `xpack`, using **add xpack.json and .xcdl.json** as message

## Special note for CMSIS packs

* add `generate-vectors.sh` (copy from another project and edit)
* with Terminal, run 

```
bash scripts/generate-vectors.sh
```

* with Eclipse, update main `README.md` with details about vectors
* add `generate-xpdsc.sh` (copy from another project and edit)
* with Terminal, run
 
```
bash scripts/generate-xpdsc.sh
```

* with Eclipse, add `cmsis_device.h` (copy from another project and edit)
* with GitHub Desktop, commit to `xpack` using **add vectors and xpdsc.json** as message

## Add content

* with Eclipse, add the `include/XXX` and `src` folders, and populate with additional files

## Add tests

* add folder `tests`
* create tests, describe them in `tests/README.md`
* add file `scripts/run-tests.sh`
* run tests (see README.md for details)
* adjust sources, if needed

## Publish the branch

* with GitHub Desktop, commit to `xpack` using **add contents and tests** as message

## For all subsequent versions

* with SourceTree, on `xpack`, merge the next commit from the `master` or `originals` branch
* resolve conflicts, if necessary
* commit to `xpack`
* re-run tests, adjust sources, if needed
* update version in `xpack.json` 
* update `NOTES.md` with tests & other details
* run the xcdl scripts to prepare yotta

```
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-module
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-readme
```

* commit to `xpack` using **update module version** as message

## Publish the branch

* with GitHub Desktop, select `xpack` and click **Publish**, to push the commits

## Change default branch to `xpack`

* with a browser, at GitHub project → Settings, configure `xpack` as **Default branch**.

## Add tags

Using the [Semantic Versioning](http://semver.org) syntax, preferably with the original CMSIC pack release version names, prefixed with `v`, as suggested by GitHub:

```
v2.6.0
```

Enter tags in chronological order, oldest first, otherwise GitHub will show them in bad order.


## With each new version

### Update originals

* with GitHub Desktop, select the `originals` branch
* with Atom, edit the `scripts/prepare.sh` script to refer to the new version
* with a Terminal, in the package folder, run the script 

```
bash scripts/prepare.sh
```

* with Eclipse, check the README.md (created by the script); if not ok, update the script and rerun
* with GitHub Desktop, commit to the originals branch; use full **archive name** as commit message
* with GitHub Desktop, select the `originals` branch and click **Sync**, to push the commits

### Merge originals into xpack

* with SourceTree, on the `xpack` branch, merge the latest commit (from the master or originals branch)
* resolve conflicts, if necessary
* commit to xpack

### For CMSIS packs

* with Terminal, run 

```
bash scripts/generate-vectors.sh
bash scripts/generate-xpdsc.sh
```

### For yotta packages

* run the xcdl scripts to prepare yotta

```
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-module
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-readme
```

### Publish

* with GitHub Desktop, commit to xpack using **update to new original version**
* with GitHub Desktop, select xpack and click **Sync**, to push the commits
* with SourceTree, add tag, and push to GitHub

## Vendor archives

These are some locations where to find archives with original code:

* the list of latest packs is available from [keil.com](https://www.keil.com/dd2/pack/)
* specific packs have URLs like http://www.keil.com/pack/Keil.STM32F4xx_DFP.2.6.0.pack, for CMSIS Packs
* [µOS++ - Vendor Archives](https://sourceforge.net/projects/micro-os-plus/files/Vendor%20Archives/)