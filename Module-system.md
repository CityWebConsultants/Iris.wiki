<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Where modules are installed](#where-modules-are-installed)
- [Enabling modules](#enabling-modules)
  - [Behind the scenes, the enabled_modules.json file](#behind-the-scenes-the-enabled_modulesjson-file)
- [Making modules](#making-modules)
  - [The *.iris.module file](#the-irismodule-file)
- [Server side code provided by a module](#server-side-code-provided-by-a-module)
- [Serving static files from a module](#serving-static-files-from-a-module)
- [Providing templates from a module](#providing-templates-from-a-module)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Iris is built to be extended and enhanced by modules. Modules can do everything from supplying template files, pages and forms to providing complex server-side functionality. This file offers a basic understanding of the module system but for more information about creating modules with specific functionality, look at the relevant API documentation for that type of functionality (forms for example). 

## Where modules are installed

Modules can be found in four different places:

* /sitesfolder/modules -  - This is where a site's custom modules should be stored.
* node_modules - As Iris modules are simply node.js modules with a *.iris.module file. They can be uploaded and installed via NPM. Iris will search through the node_modules folder for any *.iris.module file.
* iris_core/modules/core - This is where the core iris modules are found. The ones that cannot be switched off. You shouldn't edit the files in this folder unless making contributions to the main Iris system.
* iris_core/modules/extra - This is where the extra modules that come packaged with Iris but are not essential to its running are stored. Again, you should not edit the files in this folder unless you are making contributions to the main Iris system.

## Enabling modules

The easiest way of enabling modules is heading over to `/admin/modules` and ticking the modules you wish to enable. Some modules may be dependent on other modules so you will need to enable their dependencies first.

### Behind the scenes, the enabled_modules.json file

When a module is enabled it is automatically added to a file called `enabled_modules.json` inside the root of a site's folder.

This file is easy to read so can even be edited manually.  Here's an example:

```json
[{
  "name": "messages"
}, {
  "name": "angular_live_load"
}, {
  "name": "ckeditor"
}, {
  "name": "configUI"
}, {
  "name": "permissionsUI"
}, {
  "name": "entityUI"
}, {
  "name": "blocks"
}, {
  "name": "page"
}, {
  "name": "triggers"
}, {
  "name": "menu_block"
}, {
  "name": "email"
}, {
  "name": "regions"
}, {
  "name": "groups"
}]
```

## Making modules

### The *.iris.module file

For a module to be found by Iris it needs to have an `*.iris.module` configuration file. This is written in JSON format and contains information about a module's weight (the order it's loaded in), the module's name and description and any dependencies (on other modules) it may have. The weight is useful when a module's initialisation code depends on function provided by another module so it needs to be loaded after it. Weight defaults to 0. The higher the weight the later on it will load. Templates provided by a module will be given a higher priority if it has a higher weight.

Dependencies are listed by module name followed by a version number. The version number is not currently used but is there for future use.

Here's an example:

```json

{
  "name": "lists",
  "dependencies": {
    "blocks": "1"
  },
  "weight": 3
}


```

## Server side code provided by a module

Most modules will need a server side JavaScript file that defines their functionality. This should be named after the module's folder. So `mymodule.js` for example. The file itself can include other files using the Node.js require functionality (to use node.js modules already required by Iris core, use `require.main.require("nameofmodule")`. [See the node.js documentation on modules for more information](https://nodejs.org/api/modules.html)).

Once enabled a module will automatically be added to the global `iris.modules` object for example `iris.modules.mymodule`.

This provides a quick way of checking if a module has been installed inside server side JavaScript code.

```javascript

if (iris.modules.blocks) {

// do something with blocks

}

```

Each module object contains the following properties and methods.

* path - The file path to this module (read only)
* registerHook - A function for registering hooks for this module. See the hook system documentation for more information.
* registerSocketListener - A function for registering a listener for a websocket event. See the websockets documentation for more information.
* globals - This is the object you can use to provide any custom methods and variables that should be used by other modules. For example `iris.modules.mymodule.globals.myFunction = `

## Serving static files from a module

A module's folder can contain a /static subfolder which contains files that can be accessed by the public on the client side.

A file placed as `mymodule/static/hello.txt` would be accessible via a browser `http://YOURSITEURL/modules/mymodule/hello.txt`

## Providing templates from a module

A module's folder can contain a /templates folder. Templates inside this folder will automatically be added to the theme system's template lookup if the module is enabled. The module with higher weight (in its `.iris.module` file) takes priority over ones with lower weight. Templates provided by a site's theme however, always take priority over those provided by modules.

A 404 module could for example provide a 404.html page that would be used if one is not provided by a site's theme. `/modules/404/templates/404.html` 