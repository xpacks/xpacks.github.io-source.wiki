# How to create new packs manually?

These are the recommended steps to create packages and to recreate the repository for original code distributed as archives.

## Create the package

* with a browser, at GitHub, create a new git project, with `README.md`
* in GitHub Settings, remove Wikis

## Add to SourceTree 

SourceTree is required:

* to manage submodules
* to do selective merges and 
* ocasionaly for features like _Append to last commit_

On first run:

* in the Repository Browser, create New Group **xPacks**
* select the xPacks group
* New Repository → Clone from URL: https://github.com/xpacks/xpacks-repo.git

For each new repository:

* with Finder, create new folder `XXX-xpack`
* with SourceTree, Repository → Add Submodule, from GitHub RUL to new folder

## Add to GitHub Desktop 

* with GitHub Desktop, Add → select folder `XXX-xpack`

## Populate initial files

* with Atom, open the `XXX-xpack` folder, to edit files
* with Atom, edit `README.md`

```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```
* with Atom, create an `.gitignore` with the following content:
 
```
.DS_Store
Thumbs.db
.settings/
```
* with GitHub Desktop, commit, with message _update master README_
* with GitHub Desktop, Sync (to push the `master` branch)
* with GitHub Desktop, add branch `xpack`
* with GitHub Desktop, return to `master`
* with GitHub Desktop, add branch `originals`
* with Atom, in `originals`, create a new folder `scripts`
* with Atom, create `scripts/prepare.sh` (or copy from existing package); this script should download, filter and prepare the original branch

## Prepare the original files

* verify (update on subsequent runs) the VERSION definition in the script;
* with a Terminal, in the package folder, run the script 

```
bash scripts/prepare.sh
```
* with Atom, check the `README.md` (created by the script); if not ok, update the script and rerun;

## Commit the original files

* with GitHub Desktop, commit to the `originals` branch; use full archive name as commit message.

Iterate through all existing versions, in chronological order.

## Push committed branches

* with GitHub Desktop, select `master` and click Sync, to push commits
* with GitHub Desktop, select `originals` and click Sync, to push commits

## Customise package

* with GitHub Desktop, switch to `xpack`
* with Atom, edit the `.gitignore` to add

```
.yotta.json
upload.tar.gz
build/
yotta_targets/
yotta_modules/
```
* with GitHub Desktop, select initial commit
* in Eclipse, **File** → **New** → **Project** 
  * Project name: XXX-xpack
  * Disable Use default location
  * select `XXX-xpack` folder
  * Next
  * Finish
* with GitHub Desktop, commit to `xpack` using _make Eclipse project_ as message
* with SourceTree, on `xpack`, merge the first commit from the `originals` branch
* update files, if/where necessary
* commit
* add folder `test`
* create tests, describe them in `test/README.md`
* add file `scripts/run-tests.sh`
* update `README.md`
* commit on `xpack`
* for CMSIS packs, add `generate-vectors.sh` and run it
* commit
* update main `README.md` with changes & other details
* commit

Iterate for all versions.

## Push committed branches

* with GitHub Desktop, select `xpack` and click Sync, to push commits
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