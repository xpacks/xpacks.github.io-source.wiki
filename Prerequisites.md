# Prerequisites

## A serious text editor

The Notepad.exe does not count. Generally, Windows editors should be used with caution, since most of them are not very good in processing line terminators.

There are many editors available, but one that supports syntax colouring for JSON and markdown files is prefered.

Even with my known reluctance for Microsoft programs, my favourite is now [Visual Studio Code](https://code.visualstudio.com), and I recommend it, together with Eclipse for C/C++ files.

## Node.js

[Node.js](https://nodejs.org/) (or simply 'Node') is an ECMAScript (also known as JavaScript) run-time environment that also comes with a nice package manager, [npm](https://www.npmjs.com).

It is recommended to install the **Current** version of Node.js; separate install packages are available for all major platforms.


## GitHub Desktop

[GitHub Desktop](https://desktop.github.com) is a graphical tool to manage HitHub repositories. It is very convenient for simple tasks and for creating GitHub Pull Requests, but is quite limited for more advanced features.

## SourceTree 

[SourceTree](https://www.sourcetreeapp.com) is a graphical tool to manage Git and Hg repositories on macOS and Windows. It provides access to most of the advanced Git features.

In the xPack context, SourceTree can be helpful to:

* manage submodules
* do selective merges 
* ocasionaly for features like _Amend last commit_

On first run:

* in the Repository Browser, create New Group **xPacks**
* select the xPacks group

## Git global config

## Notes

Be sure CRLFs are removed during commit. For this, on OS X and Linux, set `core.autocrlf` to `input` (`true` on Windows):

macOS and GNU/Linux configuration:
```
$ git config --global core.autocrlf input
```

Windows configuration:
```
$ git config --global core.autocrlf true
```