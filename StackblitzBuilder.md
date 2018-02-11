Recently Angular projects migrated from Plunker to Stackblitz tool for sharing runnable versions of example codes. This page explains how the StackblitzBuilder works.

### Stackblitz generation
Stackblitz is a live-coding environment on the web. Most users create and save Stackblitz session code on Stackblitz’s own server. The AIO documentation does not. 

Instead, AIO hosts Stackblitz HTML definition files among its other documentation assets. When a user clicks on a “live-code” sample link, the browser sends the URL of one of these files to Stackblitz, which unpacks the definition file and displays the sample.

As part of the AIO build process, the StackblitzBuilder tool scans the AIO documentation folders, looking for `stackblitz.json` files,  and generates corresponding Stackblitz HTML definition files. 


### The HTML definition file
A Stackblitz HTML definition file represents a single Stackblitz example. A definition file contains:
every file in the example, 
an <input> element for each example file, and 
some metadata. 

The StackblitzBuilder constructs an HTML definition file based on information in a `stackblitz.json` file. 

More precisely, it generates TWO identical definition files:

`stackblitz.no-link.html`  in the `aio/content/examples/example-name` folder for the developer to try; this one is not deployed.

`stackblitz.html` in `aio/src/generated/live-examples/example-name` folder for end users; this one is deployed to the AIO servers.

#### stackblitz.json
The presence of a `stackblitz.json` file in an AIO example folder tells the Stackblitz builder to create HTML definition files for that example.

Almost every AIO example folder has a default `stackblitz.json` file named `stackblitz.json`. 

The StackblitzBuilder starts with a predefined list of boilerplate files that should always be included and another list of sample-support files that it should exclude. 

The `stackblitz.json` tells the StackblitzBuilder which other files in the example folder to include or exclude.

Here is a stackblitz.json for the angular-animations sample:
```
{
 "description": "Angular Animations",
 "files":[
   "!**/*.d.ts",
   "!**/*.js"
 ]
}
```
This JSON file tells the tool to ignore (with exclamation marks) every `d.ts` and every pure-javascript file of the “animations” example.

All other files (HTML, TS, jpeg, etc) will be included in the sample (except those in the pre-determined exclusion list).

The StackblitzBuilder iterates over every included file, stamping Google’s copyright at the bottom, stripping out the #docregion comments, and adding an <input> element to the HTML definition form.

It also adds some metadata to the definition form such as the Stackblitz example name and tags.

### Alternative examples
Some example folders have more than one `stackblitz.json` file because the corresponding documentation page provides more than one Stackblitz example.

Give the json file name for an alternative example a prefix. The StackblitzBuilder will find the following `final.stackblitz.json` file in the `~examples/reactive-forms` folder  and generate an HTML definition file named `final.stackblitz.html`:

```
{
 "description": "Angular Reactive Forms (final)",
 "files":[
   "src/styles.css",

   "src/app/app.component.ts",
   "src/app/app.module.ts",
   "src/app/data-model.ts",
   "src/app/hero.service.ts",
   "src/app/hero-detail.component.html",
   "src/app/hero-detail.component.ts",
   "src/app/hero-list.component.html",
   "src/app/hero-list.component.ts",

   "src/main-final.ts",
   "src/index-final.html"
 ],
 "main": "src/index-final.html",
 "tags": ["reactive", "forms"]
}
```
This JSON file specifies a complete list of all the files to include instead of telling the tool which files to ignore. It also supplies search tags.

Note the “main” property, which tells the tool to use `src/index-final.html` as the example’s `index.html`. The tool renames `src/index-final.html`  and `src/main-final.ts` in the HTML definition file so that Stackblitz users see `index.html` and `main.ts`.

### npm dependencies
Stackblitz looks in the HTML definition file for a `package.json` that lists the example’s npm dependencies.

Since all stackblitz are based on the CLI boilerplate, we use `aio/tools/examples/shared/boilerplate/cli/package.json` to provide all the needed dependencies to Stackblitz.
