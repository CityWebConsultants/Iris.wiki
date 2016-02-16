<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Setup & Installation](#setup-&-installation)
  - [System requirements](#system-requirements)
  - [First steps](#first-steps)
  - [Directory structure](#directory-structure)
    - [iris_core](#iris_core)
    - [node_modules](#node_modules)
    - [Home directory](#home-directory)
      - [Site folders](#site-folders)
      - [settings.json](#settingsjson)
  - [Setting up a site](#setting-up-a-site)
  - [Launching Iris](#launching-iris)
  - [Creating a first user](#creating-a-first-user)
  - [Creating a front page](#creating-a-front-page)
  - [Restarting the server](#restarting-the-server)
  - [Working with entities](#working-with-entities)
    - [Creating and editing entity types](#creating-and-editing-entity-types)
    - [Editing and creating entities](#editing-and-creating-entities)
    - [Viewing entities](#viewing-entities)
  - [Text filters/formats](#text-filtersformats)
  - [User system](#user-system)
    - [Logging in](#logging-in)
    - [Logging out](#logging-out)
    - [The user entity](#the-user-entity)
    - [Roles and permissions](#roles-and-permissions)
  - [Configuration diff, export and import](#configuration-diff-export-and-import)
  - [Logs](#logs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Setup & Installation

This guide is intended to assist with installing Iris and introduce you to creating, configuring and using sites. At the end, you'll have a functioning site hosted with Iris.

## System requirements

Iris runs on Node.js so you'll need the latest version of that installed (5.0 at the time of writing). It will also need a connection to a MongoDB database. Iris was created and tested on Windows, Linux and OSX systems so hopefully it will work on your setup. Put in an issue in the issue queue if it doesn't and we'll try to help.

## First steps

Once Iris is downloaded, run `npm install` in the root directory to install all dependencies. When adding modules that include their own dependencies or when updating Iris, you should run this process again.

## Directory structure

In the root directory you should find the core package.json file, a readme and an iris.js launch file. Once everything is installed you should have the following three directories.

* iris_core
* node_modules
* home

### iris_core

This is where the core iris files are stored along with core modules and the optional modules that are bundled with Iris. You should not edit these files as future updates to the Iris system would overwrite your changes. We have built a hook and template prioity system that should allow you to do all the overriding you want outside of this directory.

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

#### settings.json

This is where you will put the main configuration for your site including database connection details and the server port the application runs on.

* __port__: The port the Node.JS web server runs on. (80 or 3000 for example)
* __https__: set to true or false depending on whether the site is running on HTTPS.
* __https_key__: System path to the SSL key if HTTPS mode is on.
* __https_cert__: System path to the SSL certificate if HTTPS mode is on.
* __db_server__: the server hosting the database (localhost for example).
* __db_port__: The MongoDB database port (27017 for example).
* __db_name__: The name of the MongoDB database used for this application.
* __db_username__: The username (if relevant) to be used when connecting to the database.
* __db_password__: The password (if relevant) to be used when connecting to the database.

All of these variables are available for use inside a site using the `iris.config` object.

## Setting up a site

Make a new site by copying the default site (`sites/default`) to a new folder in the sites directory with a name of your choice. This directory name is important as it is the name of the site that you will use to launch it as an instance of Iris.

You should now have a folder in the sites directory. In this example, we'll say that the site is `sites/mysite`.

Inside the site folder, open `settings.json` and configure the database connection details.

Iris should now be ready to launch.

## Launching Iris

To start Iris, use the command `node iris.js site=<sitename>` in the Iris root directory. Along with the site parameter you can also pass in any of the parameters in `settings.json` to override them for this launch.

You should see a message in your console stating the server has started and giving you the port number it has started on.

Your site should now be accessible on the port you specified in `settings.json`.

The server can be shut down at any time - just use Ctrl+C in the console.

The launch script will automatically restart the site in the event of an unhandled exception. If the site fails to restart successfully after a crash, it will shut down. 

Tools like `forever` and `pm2` may be useful for administrating your sites, or running in `tmux` or `screen` sessions. For example:

```

pm2 start iris.js -- site=mysite

```

If you have multiple sites you want to run simultaneously, simply launch another instance of `iris.js` for each extra site. No further commands should be necessary.

## Creating a first user

When you first access the site, you will be asked to set up your root admin account. This is your first user account which will be set up as an admin with the ability to do anything, so make sure you set a strong password. Don't forget these credentials, or you will be locked out of your site.

Once you have created this first user, you can access the site's Admin system at `yoursiteurl/admin`.

## Creating a front page
A newly set-up site won't have any content to display on its front page (the site URL root). By default, a 404 is actually returned but with some help text on how to create a front page.

To create a front page, go to the Admin area at `/admin`. Log in with your root user credentials.

Select *Entities* from the administration menu at the top of the page.

Under the tools for the *page* entity, select *Create new*.

Fill out a title and some body text for the front page, and set the path to `/`. Save the entity.

Your site is now set up.

## Restarting the server

Whenever you change the JavaScript code of a module or enable or disable a module you will need to restart the node.js process. This does not apply to changes made to template, theme and configuration files.

Sessions are persistent after using the restart function, so no one who is logged in will be logged out when you restart.

To restart the server go to the restart page in the administration toolbar and hit the restart button. Your site will not be available while the restart takes place but it should be a process taking at most a few seconds.

## Working with entities

Content in Iris, from users to pages to menus, is based around a concept of entities.

Entities have fields for things such such as text, url paths and images. Entities themselves are stored in the MongoDB database while configuration for fields and entity types is stored in JSON files in your sites' configuration folder.

### Creating and editing entity types

To create a new entity type (for example a blog, page or message), visit the entities section in the administration menu (or /admin/entities) and select the "Create new entity type" button.

You will be presented with a form to create your new entity type.

First pick a name for your entity type. This won't usually be shown outside of the administration system but it cannot be changed easily after creation.

Then add fields to the entity type. Different field types have their own settings but every field has the following settings:

* __Field title__ - The system title of this field. This should only be set once as it's what is stored in the database.
* __Label__ - The name of the field as it appears to a user on the edit/create entity forms
* __Field description__ - Appears next to the field in the edit/create forms
* __Required__ - is this field required?
* __Can view of the client side__ - A permissions form showing whether a user of a certain role is able to see this field. If they can't it will be automatically stripped out when an entity is fetched/viewed by them. Users of the admin role can see all fields.

### Editing and creating entities

To create a new entity, visit the entities page in the administration toolbar and use the dropdown next to each one to create a new entity of that type.

To edit/delete entities of a type, select the "View content" option for an entity type.

### Viewing entities

If an entity has a "path" field it can be viewed directly at the path specified in this field.

Any entity can also be viewed at the address /entityType/entityID

For example:

```
/page/1

```

Would show a page with the entity ID of 1.

## Text filters/formats

The text format section of the administration menu can be used to select which HTML elements and attributes are allowed to be used in a field. Once created the filter can be added to a long text field in the entity type create/edit interface. Any HTML element or attribute not allowed by a text format will be wiped out before the entity is saved to the database.

List attributes and elements by commas. Don't put in opening or closing brackets.

Example:

```
H2, P, B

```

## User system

Iris comes with a user system which allows people to log in to your website/application and see/do different things depending on their role.

### Logging in

To log in to the administration system, visit /admin or /login and type in your access details.

### Logging out

To log out, either visit /logout or hit the logout button on the administration toolbar.

### The user entity

The user entity is a fieldable entity like any other, except for the password field (which is hashed and stored securely in the database), and a roles field where users can be given roles to allow various permissions.

### Roles and permissions

The base installation comes with three roles, anonymous (given automatically to not logged in users), authenticated (users that have logged in but have no extra roles (again given automatically)) and "admin". Admin allows a user to administrate the whole system so should be given sparingly.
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