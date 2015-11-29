# How to create new packs manually?

These are the recommended steps to create packages and to recreate the repository for original code distributed as archives.

## Create package

- create a new git, with README.md
- in Settings, remove Wikis
- clone to desktop; name the folder XXX.git
- open the XXX.git folder in Atom, to edit files
- edit README.md

  ```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```
- create an `.gitignore` with the following content:

  ```
.DS_Store
Thumbs.db
.project
.settings/
```
- in GitHub Desktop, commit, with message "update master README"
- in GitHub Desktop, add branch `xpack`
- in GitHub Desktop, return to `master`
- in GitHub Desktop, add branch `originals`

- add to SourceTree 
  * in the Repository Browser, create New Group **xPacks**
  * select the new group
  * New Repository → Add existing local repository; select XXX.git)

- in `originals`, create a new folder `scripts`
- create `scripts/prepare.sh` (or copy from existing package); this script should download, filter and prepare the original branch

## Commit original files

- verify (update on subsequent runs) the VERSION definition in the script;
- in the package folder, execute script 

  ```
bash scripts/prepare.sh
```
- check the `README.md` (created by the script); if not ok, update the script and rerun;
- in GitHub Desktop, commit to the `originals` branch; use full archive name as commit message.

Iterate through all existing versions, in chronological order.

## Push committed branches

For both `master` and `originals`, push commits to GitHub (Sync in GitHub Desktop).

## Customise package

- switch to `xpack`
- select initial commit
- in Eclipse, **File** → **New** → **Project** 
  - Project name: XXX-xpack
  - Disable Use default location
  - select .git folder
  - Next
  - Finish
- commit to `xpack` using _make Eclipse project_ as message


- in SourceTree, on `xpack`, merge the first commit from the `originals` branch
- update files, if/where necessary
- commit
- add `tests` & run-tests.sh
- update README
- commit on `xpack`
- for CMSIS packs, add `generate-vectors.sh` and run it
- commit
- update main `README.md` with changes & other details
- commit

Iterate for al versions

## Push committed branches

For `xpack`, push commits to GitHub (Sync in GitHub Desktop).

In GitHub Settings, set `xpack` as **Default branch**.

## Add tags

Use [semver](http://semver.org), preferably with the original CMSIC pack release version names, prefixed with `v`, as suggested by GitHub:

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

These are locations where to find archives with original code.

* [µOS++ - Vendor Archives](https://sourceforge.net/projects/micro-os-plus/files/Vendor%20Archives/)