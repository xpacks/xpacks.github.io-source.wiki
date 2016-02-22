# How to create original packs manually?

These are the recommended steps to create packages with original content.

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
* with SourceTree, Repository → Add Submodule, from GitHub URL to the new folder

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

## Create `xpack` & add custom content

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `xpack` and switch to it
* with Eclipse, **File** → **New** → **Project** 
  * Project name: XXX-xpack
  * Disable Use default location
  * select `XXX-xpack` folder
  * Next
  * Finish
* with GitHub Desktop, commit to `xpack` using **make Eclipse project** as message
* with Eclipse, delete the newly created project (without deleting files), further edits will go via the `micro-os-plus-iii-tree` project
* add `xpack.json` (copy from another project and edit)
* add COPYING, COPYING.LESSER, or LICENSE (LICENSE.pdf), if needed
* add `.xpack_ignore` (copy from another project and edit)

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
* update main `NOTES.md` with changes & other details
* run the xcdl scripts to prepare yotta

```
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-module
/Users/ilg/My\ Files/MacBookPro\ Projects/XCDL/xcdl-js.git/bin/xcdl-js update-readme
```
* with GitHub Desktop, commit to `xpack`, using **add xpack.json and .xcdl.json** as message

## Add content

* with Eclipse, add the `include/XXX` and `src` folders, and populate with files

## Add tests

* with Eclipse, add folder `tests`
* create tests, describe them in `tests/README.md`
* add file `scripts/run-tests.sh`
* run tests (see README.md for details)
* adjust sources, if needed

## Publish the branch

* with GitHub Desktop, commit to `xpack` using **add content and tests** as message
* with GitHub Desktop, select `xpack` and click **Publish**, to push the commits

## Change default branch to `xpack`

* with a browser, at GitHub project → Settings, configure `xpack` as **Default branch**.

## Add tags

Using the [Semantic Versioning](http://semver.org) syntax, preferably with the original CMSIC pack release version names, prefixed with `v`, as suggested by GitHub:

```
v2.6.0
v1.2.3-1
```

Enter tags in chronological order, oldest first, otherwise GitHub will show them in bad order.