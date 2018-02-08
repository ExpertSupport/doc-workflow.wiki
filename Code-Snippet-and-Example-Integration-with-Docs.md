This page provides the steps needed for integrating example code with your Angular docs. It also shows how to pull code snippets from these examples to your docs.

Assumption: Engineers provide a related example and e2e tests for an example app.

## Integrating a guide’s example code

Create a new folder at aio/content/examples. Give it a name that exactly matches the name of the guide. For eg: for a doc `new-guide.md`, name the folder as `new-guide`.

Create a new file inside new-guide named example-config.json

### example-config.json

Add an empty example-config.json file to the example’s root folder to tell the AIO tools that this `new-guide` is an example. By creating this file, we “flag” this folder as an example.

An empty example-config.json file is all you need for a typical example. Special cases may require setting of one of these properties:

projectType -  an enumeration with the following values: cli, systemjs, universal, i18n. The default is cli.
build - what command to use to build the project. Only used by end-to-end testing. Each projectType has a sensible default.
run - what command to use to run the project. Only used by end-to-end testing. Each projectType has a sensible default.

What is the projectType for my project? 99% it is a default CLI project.
