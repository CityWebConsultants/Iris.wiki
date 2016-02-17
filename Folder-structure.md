<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

  - [Directory structure diagram](#directory-structure-diagram)
- [Explanation of directory structure](#explanation-of-directory-structure)
  - [iris_core](#iris_core)
  - [node_modules](#node_modules)
  - [Home directory](#home-directory)
    - [Site folders](#site-folders)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Directory structure diagram

```
root
│   
├───home (your directory for custom modules, themes and files)
│   ├───sites
│   │   ├───default
│   │   └───mysite
│   │       ├───configurations
│   │       ├───files
│   │       ├───logs
│   │       ├───static (baseURL + /filename)
│   │       └───modules (site level)
│   │       │    └───mymodule
│   │       │       ├───static (baseURL + /themes/modules/mymodule/filename)
│   │       │       └───templates
│   │       └───themes (site level)
│   │           └───mytheme
│   │               ├───static (baseURL + /themes/mytheme/filename if theme enabled)
│   │               └───templates
│   ├───themes (multisite level)
│   └───modules (multisite level)
├───iris_core (core Iris directory, don't edit files in here)
│   ├───modules
│   │   ├───core
│   │   └───extra
│   └───themes
│       └───base
│           ├───static (baseURL + /themes/base/filename if theme enabled)
│           └───templates
└───node_modules
```
## Explanation of directory structure

In the root directory you should find the core package.json file, a readme and an iris.js launch file. Once everything is installed you should have the following three directories.

* iris_core
* node_modules
* home

### iris_core

This is where the core iris files are stored along with core modules and the optional modules that are bundled with Iris. You should not edit these files as future updates to the Iris system would overwrite your changes. We have built a hook and template priority system that should allow you to do all the overriding you want outside of this directory.

### node_modules

This is where all the extra node.js packages are installed. Iris modules themselves also install their dependencies into this folder automatically when running npm install from the root directory.

### Home directory

This is your folder! All your sites, custom modules, themes, templates and configuration goes in here and its subfolders.

It has two levels.

* __root level__ - if you create modules or themes directories here, modules and themes inside them will be available to any site (allowing you to run multiple sites/applications using the same modules)
* __sites folder__ - each site will have its own folder which contains files, themes, custom modules and configuration. This is where most of your custom code will go.

The home folder, or its sub sites folders will be what you put in a version control repository.

#### Site folders

Iris is set up to allow you to run multiple instances of the server from the same codebase. These instances are called sites, and consist of their own configuration and files.

The `sites` folder inside `home` contains your site configurations.

Inside you'll find the following:

* __configurations__ - importable and exportable JSON configuration files for entity types, blocks, views and more are stored here.
* __files__ - Files uploaded into your site by its users are put here.
* __logs__ - This is where logs such as error or debug logs are stored. These can be viewed in the administrative interface. Feel free to back them up to another location or delete them when needed.
* __static__ - As with a themes or module's static folder, all files here are visible via a URL: `yoursiteurl/filename` . It can contain directories which are converted to paths.
* __themes__ - An optional theme folder for themes you are bundling in with your site
* __modules__ - An optional modules folder for custom modules you are bundling in with your site
* __enabled_modules.json__ - This lists all the optional Iris modules that are enabled on this site (essential core modules are enabled automatically). The order is important as they are loaded in this order.
* __active_theme.json__ - This lists the currently active theme
* __settings.json__ - The global settings for the site can be found here.