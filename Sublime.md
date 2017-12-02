# Sublime3 Setup for this project

In the root folder, there is a sublime project configuration file:
* xxx

You can run as follows:
* Ctrl-B will compile the Typescript.
* Ctrl-Shift-B will run the Javascript.

The project defines some custom build systems for both TypeScript and JavaScript.

In order to get this all to work, three parts need to be set up:
1. For running the server and the compiled Javascript code, Nodejs.
2. For compiling Typescript, the compiler and the TypeScript-Sublime-Plugin Package for Sublime.
3. For linting Typescript, the Sublimelinter Package, the SublimeLinter-contrib-tslint Package and, TS Lint.

## Nodejs

The first thing is to install the latest version of Nodejs. This will also include npm. 
* https://nodejs.org/en/download/

Make sure the executables are on the PATH.

## Compiling Typescript

For compiling Typescript in Sublime3, you need to install two components:

Install the main compiler using npm:
* https://www.typescriptlang.org/

For working with Typescript in Sublime3, install the Typescript package using Sublime Package Control.
* https://github.com/Microsoft/TypeScript-Sublime-Plugin

This package is configured using the tsconfig json file. 
* https://github.com/phtj/gs-json/blob/master/tsconfig.json

## Linting Typescript

For linting Typescript in Sublime3, you need to install three components:

Install the main TSLint program using npm:
* https://palantir.github.io/tslint/

For executing different linters in Sublime3, install the SublimeLinter package using Sublime Package Control.
* http://www.sublimelinter.com/en/latest/

For linking the SublimeLinter to TSLink,  install the linking package using Sublime Package Control.
* https://github.com/lavrton/SublimeLinter-contrib-tslint

This package is configured using the tslint json file. 
* https://github.com/phtj/gs-json/blob/master/tslint.json

## Linting Fixers

TSLink also has fixers. 

In order to automatically fix errors in source files, run TSLint on the command line like this:

`tslint --type-check --project --fix tsconfig.json src/**/*.ts`
