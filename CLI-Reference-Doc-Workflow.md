The source for CLI reference doc lives in the [CLI git repo](https://github.com/angular/angular-cli/). To work on it, you need to [fork and clone](https://github.com/ExpertSupport/doc-workflow/wiki/Fork-and-Clone-the-Angular-Repo#one-time-setup) this repo, and submit PRs against it. That team reviews and merges into their code base, which is regularly merged into [angular/angular](https://github.com/angular/angular/). 

After a CLI merge, CLI API doc is generated and added to `aoi/cli`. You can't see the results of your changes until that happens (more on that below). 

To connect to the CLI repo, open a shell and go to your local CLI folder and verify that your upstream is `https://github.com/angular/angular-cli/` and your origin is your fork:
<pre>
cd ~/myStuff/angular-cli
git remote 
</pre>

* Sync with the CLI master branch, the same way you sync with the AIO master branch. 
* In your editor, open your local `angular-cli/` folder (rather than your local `angular` or `angular/aio` folder).

You can now create branches against CLI, edit code files, and commit and push to your origin, the same way you do with AIO. 

**Note** The CLI repo does not allow `commit --fixup`. You must have a commit message for every commit.

## Writing CLI API doc

The Angular documentation is generated from the description strings in a JSON file for each command and sub-command.  

* Commands live here:  
   `packages/angular/cli/commands/<command>/<command>.json`
* Sub-commands live here:  
   `packages/schematics/angular/<subcommand>/schema.json` 

In the JSON file for each command or sub-command, there is a `description` field at the top level containing the doc string for the command. Each property corresponds to a command argument or option, and each has its own `description` field. 

### Short descriptions

The string value of the `description` field is used as both the short description for the generated doc, and as the help text in the command shell. 

Because the command shell can only display straight text, the string cannot contain markdown notation of any kind. It can have escaped quotes and ASCII line-feeds. These descriptions should be no more than a couple of sentences. For example:

```
 "configuration": {
          "description": "A named build target, as specified in the \"configurations\" section of angular.json.\nEach named target is accompanied by a configuration of option defaults for that target.",
 ...
```

### Long descriptions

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

## Interim doc builds

You can't use yarn to see the doc generated from your changes - you have to wait until your branch is merged into the CLI master, and the CLI master is merged into angular/angular. 

If you need to see an interim doc build for the CLI, there is a CLI branch, `docs-preview`, that is fetched by a special preview build script. Everyone can write to it. Talk to Hans and Pete if you want to use it. 

*Don't know if it is still active -- need instructions for how to trigger the build and show it locally*

