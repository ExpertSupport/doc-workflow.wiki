The source for CLI reference doc lives in the CLI git repo (`https://github.com/angular/angular-cli/`). The Angular documentation is generated from the description strings in a JSON file for each command and sub-command. 

* Commands live here:  
   `https://github.com/angular/angular-cli/packages/angular/cli/commands/<command>/<command>.json`
* Sub-commands live here:  
   `https://github.com/angular/angular-cli/packages/schematics/angular/<subcommand>/schema.json` 

In the JSON file for each command or sub-command, there is a `description` field at the top level containing the doc string for the command. Each property corresponds to a command argument or option, and each has its own `description` field. 

## Short descriptions

The string value of the `description` field is used as both the short description for the generated doc, and as the help text in the command shell. Because the command shell can only display straight text, the string cannot contain markdown notation of any kind. It can have escaped quotes and ASCII line-feeds. These descriptions should be no more than a couple of sentences. For example:

```
 "configuration": {
          "description": "A named build target, as specified in the \"configurations\" section of angular.json.\nEach named target is accompanied by a configuration of option defaults for that target.",
 ...
```

## Long descriptions

If a command or sub-command needs additional doc, you can add a long description using markdown.

To create a long description, add a new "$longDescription" property to the command, option, or sub-command. The value is a reference to a new markdown file. For example: 

```
{
  "$schema": "http://json-schema.org/schema",
  "$id": "ng-cli://commands/build.json",
  "description": "Compiles an Angular app into an output directory named dist/ at the given output path. Must be executed from within a workspace directory.",
  "$longDescription": "./build-long.md",
  ...
```

Create the referenced MD file as a sibling of the *command*`.json` or `schema.json` file. The MD file contains any additional usage information for the command, sub-command, or option, as well as any examples.  

