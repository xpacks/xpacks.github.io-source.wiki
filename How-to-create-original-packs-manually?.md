# How to manually create xPacks with original content?

These are the recommended steps to create packages with original content.

## Prerequisites

See [Prerequisites](/xpacks/xpacks.github.io-source/wiki/Prerequisites).

## Create the package

* with a browser, at GitHub, select your account or one of your organisations (like [µOS++](https://github.com/micro-os-plus) or [xPacks](https://github.com/xpacks))
  * click the green **New** button to create a new repository
  * enter **Repository name**; use all lowercase and hyphens to separate words (not underscores!)
  * enter **Description** (like _An xPack with ..._)
  * select **Public**
  * enable **Initialize this repository with a README**
  * select **Add .gitignore: C++** 
  * select **Add a license: MIT License**; this is the license of choice for xPacks, but any other license of your choice is also ok
  * click the **Create Repository** button
* select the **Settings** tab
  * in the **Features** section, disable the **Wikis** option

## Clone the repository to a local folder

On macOS and Windows, the easiest way is with GitHub Desktop.

In the GitHub web interface:

* select the GitHub project
* select the **Code** tab
* click the **Clone or download** button; this will open a small **Clone to HTTPS** window
* click the **Open in Desktop** button
* in GitHub Desktop
  * create a folder where to store all xPacks (preferably named `xpacks`)
  * select it
  * add `.git` to the name proposed in the **Clone As:** field, to read something like `<project>.git`
  * click the **Clone** button

On GNU/Linux:

* select the GitHub project
* select the **Code** tab
* click the **Clone or download** button; this will open a small **Clone to HTTPS** window
* click the **Copy** icon, or explicitly copy the URL 
* in a terminal window, in a place of our choice, create a folder to store all xPacks (preferably named `xpacks`):

```bash
$ mkdir -p xpacks
$ cd xpacks
$ git clone https://github.com/<user>/<project>.git <project>.git
```

## Add to SourceTree 

With SourceTree:

* select the xPacks group
* click the **+ New Repository** button
* in the menu, select **Add Existing Local Repository**
* navigate the filesystem and select the `<project>.git` folder
* click the **Open** button

## Edit the .gitignore file

With the editor of your choice:

* add the following to `.gitignore`:
 
```
# npm/xpm
*.tgz
node_modules/
xpacks/
package/

# Windows
Thumbs.db

# macOS
.DS_Store

# Eclipse
.settings/
Debug/
Release/
test-*/
build/

# Visual Studio Code
.vscode/

# end
```

With GitHub Desktop:

* click the **1 Uncommitted Change** button (to the left of **History**)
* select the `.gitignore` file
* in the **Summary** field, enter **.gitignore: add npm & Eclipse specifics**
* click the **Commit to master** button

## Check/edit the LICENSE file

The automatically generated `LICENSE` file already includes the user name as the copyright owner. When the project is owned by an organisation, the name refers to the organisation. Probably this is not exactly what you need, and you might prefer to have your name in the copyright notice.

Check and possibly adjust to match your LICENSE requirements.

With GitHub Desktop:

* click the **1 Uncommitted Change** button
* select the `LICENSE` file
* in the **Summary** field, enter **LICENSE: update copyright owner**
* click the **Commit to master** button

## Edit the master README.md file

Although for original xPacks there are no constraints on how to organise the branches, for consistency with xPacks that use 3rd party content, it is recommended to also use an `xpack` branch for the entire content.

In this case, to warn users about this configuration, edit the `README.md` file and replace its entire content with:

```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```

With GitHub Desktop:

* click the **1 Uncommitted Change** button
* select the `README.md` file
* in the **Summary** field, enter **README.md: 'no master' notice**
* click the **Commit to master** button
* click the **Sync** button (to push the `master` branch to the server)

## Create the `xpack` branch 

With GitHub Desktop:

* select the `master` branch
* click the **Add a branch** button 
* in the **Name** field, enter **xpack**
* click the **Create Branch** button
* click the **Publish** button

With the GitHub web interface:

(as shortcut to reach it, in GitHub Desktop, select the project and right click **View on GitHub**)

* select the **Settings** tab
* select the **Branches** grouping
* change the **Default branch** to `xpack`
* click the **Update** button
* click the **I understand, update the default branch** confirmation window
 
## Create the npm package

Until the `xpm` tool will be available, use `npm` and later edit the `package.json`. 

* open a terminal in the project folder; as a shortcut, in GitHub Desktop, select the project and right click **Open in Terminal**) 

```bash
$ cd <project>.git
$ npm init
```

* as **name:** enter the scope (your npm account name or one of your npm organisations) and the project name, without `.git` (like `@micro-os-plus/diag-trace`)
* as **version:**, enter 0.0.1 if the project is in development, or accept 1.0.0 for the first stable release; generally use the [semver](http://semver.org) conventions
* as **description:**, use the same string as the GitHub project description
* as **entry point:**, accept the default, it has no significance for xPacks
* as **test command:**, or now accept the empty default
* as **git repository:**, check/update/accept the project Git URL
* as **keywords:**, enter `xpack` and any other keywords that describe your project (like c++ micro-os-plus etc), separated by spaces
* as **author:**, enter your name as you want it displayed (like Last First); you can edit it later to add email and url; 
* as **license:**, enter the [SPDX](https://spdx.org/licenses/) license identifier (like MIT)
* review the entered data, and accept the content (some of the details must be manually edited anyway)

With the editor of choice, open `package.json`.

* remove the `"main": "index.js",` definition, it is specific to JavaScript packages
* replace the short version of the **author** string with an object, like:
```json
  "author": {
    "name": "Liviu Ionescu",
    "email": "ilg@livius.net",
    "url": "http://liviusdotnet.wordpress.com"
  },
```
* if the package is inspired by other existing code, enter the author as the first contributor, for example:
```json
  "contributors": [
    {
      "name": "SEGGER Microcontroller GmbH & Co. KG",
      "email": "support@segger.com",
      "url": "https://www.segger.com/"
    }
  ],
```
* optionally, add placeholders for configuration definitions and dependencies:
```
  "config": {},
  "dependencies": {},
```
* if the dependencies are known, enter them as an object; be sure you do not use `latest`; prefer `^` for compatible:
```
  "dependencies": {
    "@ilg/drtm": "^1.2.3"
  },
```
* before the last definition, add an empty `xpack` object:
```
  "xpack": {}, 
``` 
* remove the `#readme` from the end of the `"homepage"` URL definition

If the license is not a standard one, provide the text in a `LICENSE` file and update the JSON to read:

```
{ "license" : "SEE LICENSE IN <filename>" }
```

## Edit the README.md file with actual content

With the editor of your choice:

* **do not start with H1**, since it is not shown by the npm server; H2 is ok
* after the main title, copy the project description
* explain how to install the xPack; for `npm` it is more or less redundant, but when `xpm` will be available, it is important to mention it (like `npm install @ilg/segger-jlink-rtos-plugin-sdk`)
* in the License section, use 'The original content is released under the MIT License, with all rights reserved to Liviu Ionescu.'

With GitHub Desktop:

* select the `README.md` file
* in the **Summary** field, enter **README.md: preliminary content**
* click the **Commit to xpack** button
* click the **Sync** button (to push the `xpack` branch to the server)

## Add initial release tag

With SourceTree:

* select the main menu, **Repository** → **Tag...**
* select the **Add Tag** tab
* as **Tag Name:** enter v0.0.1 (or the actual version used)
* click the **Push** button

## Publish the initial version to the npm registry

```
$ cd <project>.git
$ npm publish --access public
```

## Add more content

TODO

With Eclipse:

* create project
* create `include` and `src` folders 

## Bump version

Depending on the 'disruption' degree, chose one of the following:

```
$ cd <project>.git
$ npm version patch
$ npm version minor
$ npm version major
```



---
& add custom content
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