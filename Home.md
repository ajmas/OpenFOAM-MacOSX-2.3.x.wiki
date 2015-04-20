# OpenFOAM-2.3.x for MacOS X

## Introduction

This is the Mac fork of the OpenFOAM 2.3.x repository, focusing on MacOS X specific build of OpenFOAM. The intent is to keep this fork in sync, as much as possible, with the main Linux based version of OpenFOAM 2.3.x and any truly platform independent changes will be submitted back.

This fork also intends to make building the project easier, by avoiding the need for patch files.

## Building

### General

OpenFOAM in only available in source form and requires a basic understanding of the command-line environment. If you want to avoid the command-line, then you may want to consider other solutions.

When you clone the Git repository make sure you are doing so onto a case-sensitive file system, otherwise you will notice deltas before you even start. This is because there are artefacts in the repository that exist in both lower case and upper case form, in the same directory. For example 'dictionary' and 'Dictionary'. The HFS+ filesystem on the Mac is case-insensitve by default.

### Documented Process in OpenFOAM Wiki

See: https://openfoamwiki.net/index.php/Installation/Mac_OS/OpenFOAM_2.3.x

### Using the script

You can try the following script, which tries to cover all the requirements, to save you looking through the notes. You will need to run this from the terminal, though in general a basic understanding of the command-line environment is useful:

https://github.com/ajmas/scripts-et-al/blob/master/per-project/OpenFOAM/bin/build-macosx-macports.sh

## Code Contribution

- Create an [issue report](https://github.com/ajmas/OpenFOAM-2.3.x/issues), first checking that one doesn't already exist
- Makes your changes in your fork
- Make sure you have done a clean build and tested the changes
- Create a pull request citing the issue number in the subject line of the pull request and provide some detail on the changes.
- The pull request will be reviewed and merged in as appropriate

Note: if you feel the contribution is a platform independent break or fix, please report this in the main OpenFOAM  [issue reporting](http://www.openfoam.org/mantisbt) system, first checking it is not already reported.

## Links
- OpenFOAM: http://www.openfoam.org
- OpenFOAM Wiki: https://openfoamwiki.net/
- Source install notes for Linux: http://www.openfoam.org/download/source.php
- Where to discuss: http://www.cfd-online.com/Forums/openfoam-installation-windows-mac/151927-openfoam-2-3-x-mac-github.html