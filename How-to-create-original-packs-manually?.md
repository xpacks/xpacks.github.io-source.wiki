# How to manually create xPacks with original content?

These are the recommended steps to create packages with original content.

## Prerequisites

See [Prerequisites](/xpacks/xpacks.github.io-source/wiki/Prerequisites).

## Create the package

* with a browser, at GitHub, select your account or one of your organisations (like [µOS++](https://github.com/micro-os-plus), [GNU MCU Eclipse](https://github.com/gnu-mcu-eclipse) or [xPacks](https://github.com/xpacks))
  * click the green **New** button to create a new repository
  * enter **Repository name**; use all lowercase and hyphens to separate words (not underscores!); preferably suffix the name with `-xpack`
  * enter **Description** (like _An xPack with ..._)
  * select **Public**
  * enable **Initialize this repository with a README**
  * select **Add .gitignore: C++** 
  * select **Add a license: MIT License**; this is the license of choice for xPacks, but any other license of your choice is also ok
  * click the **Create Repository** button
* select the **Settings** tab
  * in the **Features** section, disable the **Wikis** and **Projects** options

## Clone the repository to a local folder

* select the GitHub project
* select the **Code** tab
* click the **Clone or download** button; this will open a small **Clone to HTTPS** window
* click the **Copy** icon, or explicitly copy the URL 
* in a terminal window, in a place of our choice, create a folder to store all xPacks (preferably named `xpacks`):

```console
$ mkdir -p xpacks
$ cd xpacks
$ git clone https://github.com/<user>/<project>.git <project>.git
```

## Edit the .gitignore file

With Visual Studio Code or the editor of your choice:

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

With Sourcetree or git:

* stage the `.gitignore` file
* commit with the following message: **.gitignore: add npm & Eclipse specifics**
* click the **Commit** button

## Check/edit the LICENSE file

The automatically generated `LICENSE` file already includes the user name as the copyright owner. When the project is owned by an organisation, the name refers to the organisation. Probably this is not exactly what you need, and you might prefer to have your name in the copyright notice.

Check and possibly adjust to match your LICENSE requirements.

```
MIT License

Copyright (c) 2018  Liviu Ionescu

Permission is hereby granted, free of charge, to any person obtaining a copy
...
```

With Sourcetree or git:

* stage the `LICENSE` file
* commit with the following message:  **LICENSE: update copyright owner**
* click the **Commit** button

## Edit the master README.md file

Although for original xPacks there are no constraints on how to organise the branches, for consistency with xPacks that use 3rd party content, it is recommended to also use an `xpack` branch for the entire content.

In this case, to warn users about this configuration, edit the `README.md` file and replace its entire content with:

```
This project does not use the `master` branch, please
switch to the `xpack` branch to get the project files.
```

With Sourcetree or git:

* stage the `README.md` file
* commit with the following message: **README: 'no master' notice**
* click the **Commit** button

## Create the `xpack` branch 

With Sourcetree or git:

* select the `master` branch
* click the **Branch** button 
* in the **Name Branch** field, enter `xpack`
* click the **Create Branch** button

## Publish both branches

With Sourcetree or git:

* click the **Push** button
* select the `master` and `xpack` local branches
* click the **OK** button

With the GitHub web interface:

(as shortcut, in Sourcetree, click the **View Remote** button)

* select the **Settings** tab
* select the **Branches** grouping
* change the **Default branch** to `xpack`
* click the **Update** button
* click the **I understand, update the default branch** confirmation window
 
## Create the npm package

Until the `xpm` tool will be available, use `npm` and later edit the `package.json`. 

* open a terminal in the project folder; as a shortcut, in Sourcetree, click the **Terminal** button) 

```console
$ cd <project>.git
$ npm init
```

* as **name:** enter the scope (your npm account name or one of your npm organisations) and the project name, without `-xpack.git` (like `@micro-os-plus/diag-trace`)
* as **version:**, enter 0.0.1 if the project is in early development, or accept 1.0.0 for the first stable release; generally use the [semver](http://semver.org) conventions
* as **description:**, use the same string as the GitHub project description
* as **entry point:**, accept the default, it has no significance for xPacks
* as **test command:**, or now accept the empty default
* as **git repository:**, check/update/accept the project Git URL
* as **keywords:**, enter `xpack` and any other keywords that describe your project (like c++ micro-os-plus etc), separated by spaces
* as **author:**, accept the empty default, you'll edit it later to enter full data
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
* remove the `#readme` from the end of the `"homepage"` URL definition
* optionally, add placeholders for configuration definitions and dependencies:
```
  "devDependencies": {
    "standard": "~10.0.3"
  },
  "peerDependencies": {},
  "bundledDependencies": [],
  "optionalDependencies": {},
  "engines": {
    "node": ">7.7.0"
  },
```
* if the dependencies are known, enter them as an object; be sure you do not use `latest`; prefer `~` for _about the same_:
```
  "dependencies": {
    "@ilg/drtm": "~1.2.3"
  },
```
* at the end, add an empty `xpack` object:
```
  "xpack": {}
``` 

* if the license is not a standard one, provide the text in a `LICENSE` file and update the JSON to read:

```
{ "license" : "SEE LICENSE IN <filename>" }
```

## Commit the initial package file

With Sourcetree or git:

* stage the `package.json`
* commit with the following message: **package.json: v1.0.0** or **package.json: v0.0.1**
* click the **Commit** button

## Edit the README.md file with actual content

With the editor of your choice:

* **do not start with H1**, since it is not shown by the npm server; H2 is ok
* after the main title, copy the project description
* explain how to install the xPack; for `npm` it is more or less redundant, but when `xpm` will be available, it is important to mention it (like `npm install @ilg/segger-jlink-rtos-plugin-sdk`)
* in the License section, use something like 

```
The original content is released under the [MIT License](https://opensource.org/licenses/MIT), with all rights reserved to [Liviu Ionescu](https://github.com/ilg-ul).
```

With Sourcetree or git:

* stage the `README.md` file
* commit with the following message: **README: preliminary content**
* click the **Commit** button

## Publish the initial version to GitHub

With Sourcetree or git:

* click the **Push** button (to push the `xpack` branch to the server)

## Add more content

With Visual Studio Code:

* create `include` and `src` folders 
* add files

## Commit the initial content

With Sourcetree or git:

* stage the new files
* commit with the following message: **add initial content**
* click the **Commit** button

## Add tests

* with Eclipse, add folder `tests`
* create tests, describe them in `tests/README.md`
* add file `scripts/run-tests.sh`
* run tests (see README.md for details)
* adjust sources, if needed

## Commit the initial tests

With Sourcetree or git:

* stage the new files
* commit with the following message: **add tests**
* click the **Commit** button

## Publish the branch

* with Sourcetree or git, click **Push** and select `xpack`

## Publish the initial version to the npm registry

```console
$ cd <project>.git
$ npm publish --access public
```

## Bump version

In general, depending on the 'disruption' degree, chose one of the following:

```console
$ cd <project>.git
$ npm version patch
$ npm version minor
$ npm version major
```

With Sourcetree or git:

* click **Push**, to push the commits
