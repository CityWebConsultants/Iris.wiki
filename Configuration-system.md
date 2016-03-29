<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Configuration diff, export and import](#configuration-diff-export-and-import)
- [Writing to and reading from configuration files](#writing-to-and-reading-from-configuration-files)
  - [Saving config files](#saving-config-files)
  - [Reading config files](#reading-config-files)
  - [Deleting a config file](#deleting-a-config-file)
  - [The configStore](#the-configstore)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Configuration diff, export and import

Configuration in Iris covers things like blocks you have created, menus, entity types and permissions. All configuration is in JSON format.

So that you don't accidentally overwrite changes you have made live on a server by uploading new configuration it is stored in two directories.

* Configuration
* Staging

The configuration directory and its sub folders (usually named after the module that provides the configuration) stores the live configuration that is being used by the site/application. If you make a change in the administrative interface it will automatically be pushed into this folder.

The staging directory is for saving to a version control system and importing to another instance of your site when deploying/developing.

You shouldn't need to add your live configuration folder to your version control system.

Moving configuration between these two folders can be done through the administration interface under the config option in the menu.

To move all your live configuration to the staging folder hit the export config button. To import any configuration in the staging folder into your live configuration folder hit the import config button.

The configuration user interface also comes with a system for seeing which files are different between these folders and for seeing the differences between them in a graphical diff. Any files that are different will show at the top of the configuration screen. To view what is different press the view diff button.

## Writing to and reading from configuration files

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

var config = {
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