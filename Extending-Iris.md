<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Extending Iris](#extending-iris)
  - [What is a module?](#what-is-a-module)
  - [Creating a new module](#creating-a-new-module)
    - [Create or install a module](#create-or-install-a-module)
    - [Enable a module](#enable-a-module)
    - [Defining functions and properties of a module](#defining-functions-and-properties-of-a-module)
  - [Hooks](#hooks)
    - [The hook system](#the-hook-system)
    - [Registering a hook](#registering-a-hook)
      - [thisHook](#thishook)
        - [Finishing a hook call](#finishing-a-hook-call)
      - [data](#data)
    - [Triggering a hook](#triggering-a-hook)
    - [List of hooks](#list-of-hooks)
  - [Forms](#forms)
    - [The form system](#the-form-system)
    - [Registering a form](#registering-a-form)
    - [Rendering a form](#rendering-a-form)
    - [Registering a submit handler](#registering-a-submit-handler)
    - [Altering an existing form](#altering-an-existing-form)
    - [Altering the submit handler of an existing form](#altering-the-submit-handler-of-an-existing-form)
  - [Routing](#routing)
    - [The routing system](#the-routing-system)
    - [Using Express to add API endpoints and pages](#using-express-to-add-api-endpoints-and-pages)
    - [Registering a custom page with templating](#registering-a-custom-page-with-templating)
  - [Logs](#logs)
  - [Websockets](#websockets)
    - [Registering websocket listeners in an Iris module](#registering-websocket-listeners-in-an-iris-module)
    - [Sending socket messages to users](#sending-socket-messages-to-users)
  - [Managing Entities](#managing-entities)
    - [Entity object](#entity-object)
    - [hook_entity_create](#hook_entity_create)
    - [hook_entity_edit](#hook_entity_edit)
    - [hook_entity_delete](#hook_entity_delete)
    - [hook_entity_fetch](#hook_entity_fetch)
  - [Menus](#menus)
    - [Registering and populating a menu in code](#registering-and-populating-a-menu-in-code)
  - [Adding tags (scripts, meta, css) to a page](#adding-tags-scripts-meta-css-to-a-page)
  - [Displaying messages to users](#displaying-messages-to-users)
    - [Setting a message for a user](#setting-a-message-for-a-user)
    - [Programatically reading messages for a user](#programatically-reading-messages-for-a-user)
  - [Users](#users)
    - [Roles and permissions](#roles-and-permissions)
      - [Checking permissions](#checking-permissions)
    - [Access tokens](#access-tokens)
    - [Anonymous session tracking](#anonymous-session-tracking)
  - [Configuration files](#configuration-files)
    - [Saving config files](#saving-config-files)
    - [Reading config files](#reading-config-files)
    - [Deleting a config file](#deleting-a-config-file)
    - [The configStore](#the-configstore)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Extending Iris

## What is a module?

Iris can be extended by adding modules. Modules can contain JavaScript that implements new functionality and hooks into and changes existing behaviours, as well as adding new templates for the theming system and defining new entity types. Essentially anything can be changed by adding a module.

## Creating a new module

### Create or install a module

To extend Iris by creating a new module, create a directory in your sites/modules folder named after the module (lowercase letters and underscores only are recommended).

Within this file, put in a JavaScript file named the same thing as your module folder.

mymodule/mymodule.js for example.

In this file, register the file as an Iris module by using the iris.registerModule function.

```javascript

iris.registerModule("mymodule");

```

To have your module recognised by Iris, you must add a `.iris.module` file, named after your module (i.e. the same as the name of the module folder), containing the following data as JSON:

* **name** - a nicely formatted name for the module that will be displayed to the user
* **description** - a short description of what your module does
* **rank** - lower ranked modules are loaded first. To ensure that the module's dependencies are available on load, the module's rank should be higher than all of the ranks of its dependencies.
* **dependencies** - any modules that this module depends on to function, as an object with the key: module name and value: module version.

Here is an example from menu_block.iris.module:

```
{
  "name": "menu block",
  "description": "Module that provides menu blocks.",
  "rank": 2,
  "dependencies": {
    "blocks": "1",
  }
}
```

### Enable a module

Go to `/admin/modules`, find your module in the list, and enable it through the UI.

Enabled modules are tracked in the site's enabled_modules.json file.

If you are having trouble enabling a module, make sure to check the logs for error messages or warnings relating to the module.

### Defining functions and properties of a module

When a module is created and enabled it is automatically added to the global iris.modules object.

For example: `iris.modules.mymodule`

This object has the following properties.

* __path__ - fixed, non-editable path to the module's folder
* __registerSocketListener__ - allows a module to register a websocket listener. See the documenation on websockets.
* __registerHook__ allows a module to register a hook (see the documenation on the hook system)
* __globals__ - An object for a modules custom properties and functions. This is the only part of a module that is directly writeable. It is also accessible by other modules. For example _iris.modules.mymodule.myfunction()_

Modules can also have their own package.json files for defining dependencies. These dependencies are installed into the root node_modules folder when calling the root _NPM install_. See node.js/npm documenation for information on writing package.json files.

## Hooks

### The hook system

Most of the core Iris functionality is based around a system of hooks.

Hooks are chains of events that a module can latch onto and optionally pass/change parameters passed to subsequent hooks in the chain.

### Registering a hook

Hooks need to be registered by Iris modules (see the section on creating Iris modules).

Only one instance of the same hookcan be registered by a single Iris module using its registerHook function.

Here's an example:

```JavaScript

iris.modules.myModule.registerHook("hook_my_hook", 0, function(thisHook, data){

  if(thisHook.const.good === true) {

    thisHook.finish(true, data);

  } else {

    thisHook.finish(false, data);

  }

})

```

The first parameter to registerHook is then name of the hook. The second is the weight/rank of the hook instance (higher weights get called later in the chain), the final parameter is the function that contains the actual hook callback.

This always gets two parameters.

#### thisHook

The thisHook parameter stores information about the currently called hook, any parameters passed to it by the first triggering of the hook, the user that triggered the initial the hook and callbacks for success or fail actions.

* __thisHook.const__ - This stores parameters that are accessible to every hook in the chain. Its contents cannot be changed.
* __thisHook.authPass__ - This is the authPass of the user that called the hook, containing their user id and roles.
* __thisHook.finish__ - This is a function that allows a user to finish the current hook instance in either a pass or a fail.

##### Finishing a hook call

In order for a hook to move along in the chain, each instance __must__ finish or the hook will stall forever. It can either pass or fail. Both pass and fail are triggered through the thisHook.finish function.

This function takes two parameters. The first is a boolean (true/false) that states whether the hook succeeds or fails. If it fails, any subsequent hooks in the chain will not be called and the hook's fail function will run. The second parameter is a data object (usually the same or modified data object as the hook instance was passed) to pass to the next hook or the hook's fail function.

For example

```
data.hello = "world";

thisHook.finish(true, data);

```

adds the hello property to the data object and passes that to the next hook in the chain.


#### data

This is the optional, mutable data object that is passed between hooks in a chain.

### Triggering a hook

To trigger a hook, use the iris.hook function.

For example

```
iris.hook("hook_example", req.authPass, contants, variables).then(function(success){

  iris.log("info", success);

}, function(fail){

  iris.log("error", fail)

})

```

The parameters, in order are:

* The name of the hook
* The authPass of the user calling the hook. You can also pass in the string "root" to run the hook as an admin user.
* An object of constants to pass through to the hook.
* Additional variables to pass through the hook (this forms the data parameter for the first hook instance in the chain)

The hook returns a JavaScript ECMASCRIPT 5 promise so you can respond with a different function after the hook chain completes depending on if it passes or fails. This complete function gets the final data object that was passed to the final thisHook.finish function in the chain.

### List of hooks

For the list of hooks provided by the core modules (and extras provided in the standard distribution), please refer to the **JSDoc** documentation. It includes lists of internal functions and hooks as well as descriptions of what they do.

## Forms

### The form system

Iris includes a Form system. This allows for creating fully working HTML forms from simple JSON schemas, including submit handlers that work using the hook system, allowing other modules to hook into the form and extend it if necessary.

### Registering a form

To register a form in Iris, use the hook_form_render_FORMNAME hook. Forms in Iris are rendered using the JSON Form library (ulion.github.io/jsonform/). The hook_form_render hook gets a data object containing a schema, form and value object that can be added to using the JSON Form field types. For example:

``` JavaScript

iris.modules.myModule.registerHook("hook_form_render_myForm", 0, function(thisHook, data){

  data.schema.title = {

    "type": "text",
    "title": "My title",
    "description": "Put a title here"

  }

  thisHook.finish(true,data)

})

```

Additional hooks in the chain can add additional fields so modules can alter this form or one provided by the core system if they need to.

View the [JSON Form](https://github.com/joshfire/jsonform) documentation to see what field types are available.

TODO: Describe field widgets in Iris. Widgets can be used to change how fields are rendered.

### Rendering a form

To render a form on a page simply use an embed like:

```

[[[form formName]]]

```

Additional parameters can also be passed through which are available in the thisHook object of the render function.

```
[[[form formName,helloworld]]]

```

### Registering a submit handler

The hook_form_submit_FORMNAME hook can be used to register an action. Its optional data object is a function that acts on the express res object and returns a url to redirect to. Parameters from the form are stored in thisHook.const.params

``` JavaScript

iris.modules.myModule.registerHook("hook_form_submit_myForm", 0, function(thisHook, data){

  // Do something with the form data stored in thisHook.const.params

  thisHook.finish(true, function(res) {

    res.send("/home")

  })

})

```

### Altering an existing form

By invoking `hook_form_render` with a rank of 1 or higher, it is possible to make changes to a form once the hook that initially created it has finished.

For example, in order to edit myForm and add a field:

``` JavaScript

iris.modules.myModule.registerHook("hook_form_render_myForm", 1, function(thisHook, data){

  data.schema.newfield = {

    "type": "text",
    "title": "My extra field",
    "description": "This extra field was added by another module!"

  }

  thisHook.finish(true,data)

});
```

### Altering the submit handler of an existing form

By invoking `hook_form_submit` with a rank of 1 or higher, it is possible to make changes or even completely override how a form is handled.

Say we would like to count submissions of myForm:


``` JavaScript

iris.modules.myModule.registerHook("hook_form_submit_myForm", 0, function(thisHook, data){

  thisHook.finish(true, function(res) {

    iris.myModule.globals.myFormSubmissions.push(thisHook.const.params);

  })

})

```

## Routing

### The routing system

Iris' routing system is based on Express, a popular library for Node. It handles the loading of entities and error pages, and allows for modules to register new API endpoints and even entirely new pages.

The documentation for Express may be useful for developing modules that need to serve up their own custom pages or manage their own API. It can be found at **http://expressjs.com**.

### Using Express to add API endpoints and pages

The Express `app` object is made available as the global object `iris.app`.

To add a handler for an HTTP request on a given URL, use `iris.app.get` and `iris.app.post`, like below:

``` JavaScript
iris.app.get("/admin/regions", function (req, res) {

  res.send("This is the response");

});
```

The `req` object is the Express **request** object, which includes req.params for route parameters and req.query for the GET query string.

The `res` object is the Express **response** object, which has a .send() method for returning data.

For more information on how to use Express, check out its documentation and the below example.

### Registering a custom page with templating

The frontend module's parseTemplateFile function can be used to run a custom module page through the Iris theme system.

Create an HTML template in your modules /templates folder.

Then set up a standard express handler for the page.

iris.modules.frontend.globals.parseTemplateFile takes the following parameters in order.

* An array of template suggestions to look for (page, helloworld) would look for page_helloworld.html, then page.html
* An array of HTML wrapper template suggestions to look for
* An object to be passed to the handlebars templating engine which can then be used on the HTML page templates.
* An authPass with which to run the page.
* The express req object (for cookies and other request information)

This returns a JavaScript promise.

Here's an example from the regions page in the admin system.

```JavaScript

iris.app.get("/admin/regions", function (req, res) {

  iris.modules.frontend.globals.parseTemplateFile(["admin_regions"], ['admin_wrapper'], {
    blocks: iris.modules.blocks.globals.blocks,
  }, req.authPass, req).then(function (success) {

    res.send(success)

  }, function (fail) {

    iris.modules.frontend.globals.displayErrorPage(500, req, res);

    iris.log("error", e);

  });

})


```

## Logs

The logs page shows any messages that the system has reported including logs when an entity has been created, edited or deleted, when the server has been restarted and error messages generated by the system.

The logs are all stored as JSON in the logs folder of your site's folder within the home/sites/YOURSITENAME/logs directory.

The logs are colour coded based on their level. The available log levels are:

* trace
* debug
* info
* warn
* error
* fatal

To log within an Iris module use the iris.log() function. For example:

```
iris.log("info", "a page was created")

```

To clear the logs, delete the log file in the logs directory. A new one will be created and written to.
## Websockets

### Registering websocket listeners in an Iris module

An iris module's registerSocketListener function can be used to listen to a socket event. It takes the name of the socket event to listen for and a callback function which contains both the socket calling it and the data in the original socket event.

```javascript

iris.modules.mymodule.registerSocketListener("myMessage", function(socket,data){

  socket.emit("received", data); //Sends the data back to the socket that sent it with a received message

})

```

### Sending socket messages to users

The iris.sendSocketMessage function can be used to send a message to a list of user ids or all connected users.

This takes three parameters.

* An array of userids. The string "*" is a wildcard that sends to all users.
* The name of the socket message to send.
* Data to send with the message.

```
iris.sendSocketMessage(["*"], "entityCreate", data[0]);

```

## Managing Entities

### Entity object

The entity object is how an entity is stored in the database, and how it is defined when saving and manipulating entities.

An example:
```
{ "title" : "Example Page", "body" : "<p>This is the example page.</p>\r\n", "path" : "/example", "entityAuthor" : "Admin", "entityType" : "page", "_id" : ObjectId("55e82ef17d9bfba144055df9") }
```

The object consists of each field on the entity, plus entityType and entityAuthor, which are metadata.

### hook_entity_create

Takes, as data, an entity object:

* entityType - the entity type
* entityAuthor - the userid of the entity author

Followed by all the entity's fields.

### hook_entity_edit

This takes the same entity object as `hook_entity_create`, but should include an existing `_id`. The existing entity will be overwritten.

### hook_entity_delete

This takes, as data, the entity ID to delete (as **eid**) and its entity type (as **entityType**). The entity will be permanently deleted.

### hook_entity_fetch

This takes queries for an entity. See the "Entity fetch embeds" section of the Theming and Frontend guide for the general format of entity queries.

Takes, as data:

* **entities** - the entity types to search for, as an array of strings
* **queries** - the entity queries; see below
* **limit** - the number of items to return (see Entity fetch embeds)
* **sort** - the sorting method (see Entity fetch embeds)
* **skip** - the offset from the start to return entities from (see Entity fetch embeds)

The queries should be passed as an array of entity queries, themselves JavaScript objects.

The queryList should look something like this:

```
queryList = [{
  entities: "page",
  queries: [{
    field: 'eid',
    operator: 'IS',
    value: '3'
  }]
}]
```

As you can see, the `queries` object contains separate entries for `field`, `operator` and `value`.

## Menus

### Registering and populating a menu in code

The menu module provides `registerMenu` and `registerMenuLink` functions that allow modules to create menus and add links to them.

Links may be added to the top level of a menu, or nested under an existing link as a submenu. Links are attached to a parent link based on the **URL path** of the parent link.

`registerMenu` takes the (internally used) name of the menu to create.

```
// Create a new menu called "people"

iris.modules.menu.globals.registerMenu("people");
```

`registerMenuLink` takes the following parameters

* the name of the menu to add this link to
* (optional) the URL path of the **parent link** if adding a submenu
* the URL path that this link should point to
* the title of the link
* the weight of the menu item; lower weights are sorted higher in the menu when rendering

As an example:

```
// Add "John Smith" to the people menu

iris.modules.menu.globals.registerMenuLink('people', null, '/profiles/jsmith', 'John Smith', 1);
```

## Adding tags (scripts, meta, css) to a page

More information to come...

```

iris.modules.forms.registerHook("hook_frontend_template_parse", 0, function (thisHook, data) {
    
    // Add scripts for forms
    
    data.variables.tags.headTags["jQuery"] = {
    type: "script",
    attributes: {
      "src": "/modules/admin_ui/jsonform/deps/jquery.min.js"
    },
    rank: 0
  }

thisHook.finish(true, data);

});

```

## Displaying messages to users

### Setting a message for a user

The `iris.message` function is used to save a message for a user ready to be displayed when they next load the page. The messages are made available in every template as `{{iris_messages}}`. Once the message has been displayed to the user, it is deleted.

`iris.message` takes these parameters:

* the **userid** to send the message to
* the **message** content
* the message **type** - a tag that categorises the message

### Programatically reading messages for a user

The `iris.readMessages` function takes a userid and returns the user's available messages. It removes the messages that have been read. This is where the `{{iris_messages}}` variable works from and in most cases, simply using that variable should suffice.

## Users

### Roles and permissions

The base installation comes with three roles, anonymous (given automatically to not logged in users), authenticated (users that have logged in but have no extra roles (again given automatically)) and "admin". Admin allows a user to administrate the whole system so should be given sparingly.

More roles can be added with one line of code in a custom module.

```javascript

iris.modules.auth.globals.registerRole("contributor");

```

This instantly makes it visible and usable in the permissions user interface. How a role is assigned to a user is up to you and your module.

Some permissions have already been created such as permissions to create, delete, view and edit entities of various types. Modules can register additional permissions.

```javascript

iris.modules.auth.globals.registerPermission("can make access token", "auth", "this allows a user to make access tokens for other users to access the system")

```

To grant or revoke a permission for a role, visit the permissions tab in the administration toolbar and select/unselect the relevat box for the role/permission. Then hit save at the bottom on of the form.

#### Checking permissions

To check a permission within a module use the iris.modules.auth.globals.checkPermissions function. This takes an array of permissions and an authPass to check against. It returns true or false.

```

if (iris.modules.auth.globals.checkPermissions(["my permission"], thisHook.authPass)) {

// This is run if the authPass has the "my permission" permission.

}


```

### Access tokens

Every time a user is given access to the system an access token/authPass is generated for them. This contains a list of access tokens with timestamps (allowing them to be logged in from different devices for example), their user id and a list of roles. All authentication is managed through this system of authentication passes.

Once a user logs in using the user system, the optional sessions module saves the token and userid as a cookie in the user's browser so that they can make repeated requests to the system without having to log in every time.

### Anonymous session tracking

Anonymous sessions are given an authPass with a unique userid of the format `anon_<id>`, e.g. `anon_a3ec5e9ab42e4d1f1f09d23`. This can be used to track and interact with a specific anonymous user.

## Configuration files

Configuration data for your module can be saved to the running site's `configurations` folder as JSON files. This data can be written, read and deleted through the use of the following functions in your module. When a configuration file is saved or loaded, it is also cached in memory for quick access. The cache is cleared upon the file being saved again, and is not retained after the server is restarted.

### Saving config files

The `iris.saveConfig` function allows you to save a JavaScript object to a configuration file. It takes the following parameters:

* **configuration object** - the object to save
* **configuration folder** - the folder in the site's `/configurations` directory into which the file should be saved;  this should in most cases be the name of your module, or a subdirectory of one named after your module. Examples would be `/mymodule` and `/mymodule/widgets/`.
* **file name** - filename to save the config under; will have `.json` extension appended.
* **callback to run on success**
* **callback to run on failure**

Example:

```
var widgetName = "mywidget";

var widget = {
  foo: "bar"
};

// If the filename is supplied by the user or otherwise uncertain, pass it through sanitizeFileName
iris.saveConfig(config, "widgets", iris.sanitizeFileName(widgetName), function () {

  console.log("Success!");

}, function (fail) {

  console.log(fail);

});
```

### Reading config files

Reading config files is accomplished through the use of `iris.readConfig`. This is a promise, and it takes:

* **the containing directory** in the site's `/configurations` folder in which the file should be read from.
* **the file name** of the config file (does not include `.json` extension).

Example:

```
iris.readConfig('widgets', 'mywidget').then(function (config) {

  // config is now accessible as a standard JavaScript object

}, function (fail) {

  console.log(fail);

});
```

### Deleting a config file

The `iris.deleteConfig` function removes a configuration file entirely. It takes the containing directory and file name of the configuration file, as with reading and saving configuration files, and a single callback which takes one parameter: `err`, which is true if an error occurred or false otherwise.

Example:

```
iris.deleteConfig("textformats", format, function (err) {

    if (err) {

      console.log(err);

    } else {

      console.log("Config file deleted!");

    }

});
```

### The configStore

As noted above, configuration files are cached in memory. This cache is stored as `iris.configStore`. It should not be accessed directly.