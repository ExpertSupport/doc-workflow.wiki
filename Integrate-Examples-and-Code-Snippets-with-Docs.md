This page shows how to integrate a code example into `aio/content/examples` folder of AIO docs. It also explains how to add code snippets from the marked doc regions in examples to your Angular docs. 

Assumption: Engineers provide the code example and e2e tests that support a doc.

## Integrating a guide’s example code

To integrate an engineer provided example:

1. Create a new folder at `aio/content/examples`. 
1. Give it a name that exactly matches the name of the guide it supports. For eg: for a doc guide `new-guide.md`, name the example folder as `new-guide`.
1. Copy the example files to the newly created folder.
1. Check the folder to see whether it has the following files in it:
     * example-config.json
     * index.html
     * main.ts
     * e2e spec file

    If the folder does not contain any of the above files, follow the [Creating missing files](#creating-missing-files) section to create those files. Otherwise, go to the [Running the example](#running-the-example) section.

### Creating missing files

Add an empty `example-config.json` file to the example’s root folder to tell the AIO tools that this `new-guide` is an example. By creating this file, we “flag” this folder as an example.

An empty `example-config.json` file is all you need for a typical example. Special cases may require setting of one of these properties:

* `projectType` -  an enumeration with the following values: cli, systemjs, universal, i18n. The default is cli.
* `build` - what command to use to build the project. Only used by end-to-end testing. Each `projectType` has a sensible default.
* `run `- what command to use to run the project. Only used by end-to-end testing. Each `projectType` has a sensible default.

What is the projectType for my project? 99% it is a default CLI project.

### Populating the example with the boilerplate

Navigate to the angular/aio folder and execute:

	$ yarn boilerplate:add

This command will read the `example-config.json` files from all examples and populate each of them with the correct boilerplate (CLI / SystemJS / i18n / universal). CLI by default.

It also establishes a symlink to `angular/aio/tools/examples/shared/node_modules` which is the runtime home of all example packages.

NOTE FOR WINDOWS USERS: You need an administrator console to run the previous command because of the symlink.

### Create other missing files
The following essential files are not installed into your example by the `boilerplate:add`:

* index.html
* main.ts
* e2e spec file

While every sample must have these files, each sample is free to have a custom version and the tooling shouldn’t overwrite them.

To get an initial version for your sample, copy on from one of the other examples of the same type.

## Running the example
Sometimes you would like to run the project to see how it looks in the browser. First, navigate to the project folder:

	$ cd aio/content/examples/new-guide

And execute:

	$ ng serve --preserve-symlinks

NOTE: the `--preserve-symlinks` flag is not necessary to run, but will remove some warnings regarding our special setup at AIO. Nothing to worry about.

Navigate to localhost:4200 to see your example on the site.

### Working with an e2e spec file

The e2e tests for an app reside in the `app.e2e-spec.ts` file inside the `examples/new-guide/e2e/` folder.

To run the rests for your sample, run the following command from the aio folder:
```sh
$ yarn example-e2e --filter=new-guide
```
The `--filter=new-guide` flag confines the E2E test-run to your sample.

The e2e spec file ensures that the example works as expected.
The Angular CI process runs your E2E tests automatically after every commit to github. The Angular Core team relies on these sample e2e spec files to check for regressions as they repair and enhance Angular itself.

> You might also be interested in:
> - [StackblitzBuilder](StackblitzBuilder) Tool

## Integrating code-snippets from example code

When possible, you should source code snippets in your doc from a working example code. To derive code snippets from an example, first you surround the code fragment in the source file with a named `docregion` and then you reference that `docregion` in the region attribute of the ```<code-example>``` tag. 

See the [code-snippets section](https://angular.io/guide/docs-style-guide#code-snippets) of the Angular docs style guide to learn how to mark doc regions in the example code and to make corresponding references in your docs.

