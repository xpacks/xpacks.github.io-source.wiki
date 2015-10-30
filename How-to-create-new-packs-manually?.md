# How to create new packs manually?

These are the recommended steps to create packages and to commit original code.

## Create package

- create a new git, with README.md
- in Settings, remove Wiki
- clone to desktop; name the folder XXX.git
- add to SourceTree 
  * in the Repository Browser, create New Group **xPacks**
  * select the new group
  * New Repository → Add existing local repository; select XXX.git)
- open the XXX.git folder in Atom, to edit files
- create an `.ignore` with the following content:

  ```
.DS_Store
Thumbs.db
```
- in SourceTree, 
  * select master, initial commit
  * create a new branch named `originals` and switch to it
- create a new folder `scripts`
- create `scripts/prepare.sh` (or copy from existing package); this script should download, filter and prepare the original branch

## Commit original files

- verify (update on subsequent runs) the VERSION definition in the script;
- in the package folder, execute script `bash scripts/prepare.sh`;
- check the `README.md` (created by the script); if not ok, update the script and rerun;
- either with SourceTree or GitHubDesktop, commit to the `originals` branch; use full archive name as commit message.

Iterate through all existing versions, in chronological order.

## Customise package

- switch to master
- select initial commit
- in Eclipse, **File** → **New** → **Makefile Project with Existing Code** (XXX-xpack, Cross ARM GCC)
- add `./settings/` to `.gitignore`
- commit using _make Eclipse project_ as message

- on master, merge the first commit from the `originals` branch
- update files, if/where necessary
- commit
- update main `README.md` with changes & other details
- add `README_XXX.md` to include & src
- for CMSIS packs, add `generate-vectors.sh` and run it
- commit

Iterate for al versions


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