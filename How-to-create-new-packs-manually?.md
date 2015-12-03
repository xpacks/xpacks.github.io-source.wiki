# How to create new packs manually?

These are the recommended steps to create packages and to recreate the repository for original code distributed as archives.

## Prerequisites

* with a browser, at GitHub, clone `xpacks/repo` to GitHub Desktop
* open the project with Eclipse; later on all edits from Eclipse will be done via this project

## Create the package

* with a browser, at GitHub, 
  * create a new repository
  * enter Description
  * select Public
  * with Initialize this repository with a README
  * click Create Repository
* in GitHub Settings, remove Wikis

## Add to SourceTree 

SourceTree is required:

* to manage submodules
* to do selective merges 
* ocasionaly for features like _Amend last commit_

On first run:

* in the Repository Browser, create New Group **xPacks**
* select the xPacks group
* New Repository → Clone from URL: https://github.com/xpacks/xpacks-repo.git

For each new repository:

* with Finder, go to `xpacks-repo.git`, navigate down and create a new folder `XXX-xpack`
* with SourceTree, Repository → Add Submodule, from GitHub URL to new folder

## Add to GitHub Desktop 

* with GitHub Desktop, Add → select folder `XXX-xpack`

## Populate the `master` branch

* with Eclipse, open the `XXX-xpack` folder, to edit files
* with Eclipse, edit `README.md`

```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```
* with Eclipse, create an `.gitignore` with the following content:
 
```
.DS_Store
Thumbs.db
.settings/
```
* with GitHub Desktop, commit, with message **update master README**
* with GitHub Desktop, Sync (to push the `master` branch)

## Create the `originals` branch

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `originals`
* with Eclipse, in `originals`, create a new folder `scripts`
* with Eclipse, create `scripts/prepare.sh` (or copy from existing package); this script should download, filter and prepare the original branch

## Prepare the original files

* verify (update on subsequent runs) the VERSION definition in the script;
* with a Terminal, in the package folder, run the script 

```
bash scripts/prepare.sh
```
* with Eclipse, check the `README.md` (created by the script); if not ok, update the script and rerun;

## Commit the original files

* with GitHub Desktop, commit to the `originals` branch; use full archive name as commit message.

Iterate through all existing versions, in chronological order.

## Publish the `originals` branch

* with GitHub Desktop, select `originals` and click Publish, to push commits

## Create `xpack` & customise package

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `xpack` and switch to it
* with Eclipse, edit the `.gitignore` to add

```
.yotta.json
upload.tar.gz
build/
yotta_targets/
yotta_modules/
```
* with Eclipse, **File** → **New** → **Project** 
  * Project name: XXX-xpack
  * Disable Use default location
  * select `XXX-xpack` folder
  * Next
  * Finish
* with GitHub Desktop, commit to `xpack` using _make Eclipse project_ as message
* with Eclipse, delete the newly created project (without deleting files), further edits will go via the `xpacks-repo` project

Merge the oldest original version:

* with SourceTree, on `xpack`, merge the first commit from the `originals` branch
* resolve conflicts, if necessary
* commit to `xpack`
* add `xpack.json` (copy from another project and edit)
* add LICENSE.txt (or .pdf), if needed
* add `.xcdl.json` (copy from another project and edit)
* update main `README.md` with changes & other details
* with GitHub Desktop, commit to `xpack`, using **add xpack.json and .xcdl.json** as message

For CMSIS packs:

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

Add tests:

* add folder `test`
* create tests, describe them in `test/README.md`
* add file `scripts/run-tests.sh`
* run tests (see README.md for details)
* adjust sources, if needed
* with GitHub Desktop, commit to `xpack` using **add tests** as message

For all subsequent versions:

* with SourceTree, on `xpack`, merge the next commit from the `originals` branch
* resolve conflicts, if necessary
* commit to `xpack`
* re-run tests, adjust sources, if needed
* update main `README.md` with changes & other details
* commit to `xpack`

## Publish the branch

* with GitHub Desktop, select `xpack` and click Publish, to push the commits
* with a browser, at GitHub project → Settings, configure `xpack` as **Default branch**.

## Add tags

Using the [Semantic Versioning](http://semver.org) syntax, preferably with the original CMSIC pack release version names, prefixed with `v`, as suggested by GitHub:

```
v2.6.0
```

Enter tags in chronological order, oldest first, otherwise GitHub will show them in bad order.

## Notes

* Be sure CRLFs are removed during commit. For this set `core.autocrlf` to `input` (on OS X and Linux; use `true` on Windows:

  ```
git config --global core.autocrlf input
# Configure Git on OS X or Linux to properly handle line endings

git config --global core.autocrlf true
# Configure Git on Windows to properly handle line endings
```

## Vendor archives

These are some locations where to find archives with original code:

* at Keil, URLs like http://www.keil.com/pack/Keil.STM32F4xx_DFP.2.6.0.pack, for CMSIS Packs
* [µOS++ - Vendor Archives](https://sourceforge.net/projects/micro-os-plus/files/Vendor%20Archives/)