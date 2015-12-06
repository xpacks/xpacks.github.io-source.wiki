# Prerequisites

## Eclipse repo project

* with a browser, at GitHub, clone `xpacks/repo` to GitHub Desktop
* open the project with Eclipse; later on all edits from Eclipse will be done via this project

## SourceTree 

SourceTree is required:

* to manage submodules
* to do selective merges 
* ocasionaly for features like _Amend last commit_

On first run:

* in the Repository Browser, create New Group **xPacks**
* select the xPacks group
* New Repository → Clone from URL: https://github.com/xpacks/xpacks-repo.git

## Git global config

## Notes

Be sure CRLFs are removed during commit. For this, on OS X and Linux, set `core.autocrlf` to `input` (`true` on Windows):

  ```
git config --global core.autocrlf input
# Configure Git on OS X or Linux to properly handle line endings

git config --global core.autocrlf true
# Configure Git on Windows to properly handle line endings
```
