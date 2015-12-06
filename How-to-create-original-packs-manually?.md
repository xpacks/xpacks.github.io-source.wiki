# How to create original packs manually?

These are the recommended steps to create packages with original content.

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
.settings/
.yotta.json
Thumbs.db
build/
upload.tar.gz
yotta_modules/
yotta_targets/
```
* with GitHub Desktop, commit, with message **update master README**
* with GitHub Desktop, Sync (to push the `master` branch)

## Create `xpack` & add custom content

* with GitHub Desktop, select the `master` branch
* with GitHub Desktop, add branch `xpack` and switch to it
* with Eclipse, **File** → **New** → **Project** 
  * Project name: XXX-xpack
  * Disable Use default location
  * select `XXX-xpack` folder
  * Next
  * Finish
* with GitHub Desktop, commit to `xpack` using _make Eclipse project_ as message
* with Eclipse, delete the newly created project (without deleting files), further edits will go via the `xpacks-repo` project
* add `xpack.json` (copy from another project and edit)
* add LICENSE.txt (or .pdf), if needed
* add `.xcdl.json` (copy from another project and edit)
* update main `NOTES.md` with changes & other details
* with GitHub Desktop, commit to `xpack`, using **add xpack.json and .xcdl.json** as message

Add tests:

* add folder `test`
* create tests, describe them in `test/README.md`
* add file `scripts/run-tests.sh`
* run tests (see README.md for details)
* adjust sources, if needed
* with GitHub Desktop, commit to `xpack` using **add tests** as message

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
