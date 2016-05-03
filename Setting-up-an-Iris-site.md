<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Step 1 - Install Iris](#step-1---install-iris)
- [Step 2 - Set up a site](#step-2---set-up-a-site)
- [Run the site](#run-the-site)
- [Set up your first user account and log in.](#set-up-your-first-user-account-and-log-in)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This guide will walk you through the installation of an Iris site. Further guides will deal with the functionality of this site.

## System requirements

Iris runs on Node.js so you'll need the latest version of that installed (5.0 at the time of writing). It will also need a connection to a MongoDB database. Iris was created and tested on Windows, Linux and OSX systems so hopefully it will work on your setup. Put in an issue in the issue queue if it doesn't and we'll try to help.
## Install Iris

* Install the latest version of Node.js and set up an instance of MongoDB.
* Clone or download the Iris repository from https://github.com/CityWebConsultants/Iris
* Run `NPM install` to install Iris' dependencies and dependencies of any submodules.

## Set up a site

* Create a working directory
* Install iris via npm inside the new project directory

```
npm install irisjs
```

* Create a launch file in the root of the project. Call it something like `mysite.js`. In this file, require the `irisjs` module and pass in some configuration options. For example:

```JavaScript

var config = {
  "sitePath": "/mysite", // this is where your configuration and templates will go 
  "port": 4000, // the port the site will run on
  "https": false, // using SSL?
  "https_key": "", // see above
  "https_cert": "", // see above
  "db_server": "localhost", // where is the MongoDB database running?
  "db_port": 27017, // which port is the database running on?
  "db_name": "test1", // what do you want the database name to be?
}

require("irisjs")(config);
```

* Run this file using node.js:

```
node mysite.js
```

## Run the site

* If everything's working you should be shown a message in your console showing you which port Iris is running on. It'll be the one in your `settings.json` file (unless you added a port parameter).
* Navigate to the port in your browser on the server you're running on. For example `localhost:4000`

## Set up your first user account and log in.

* You'll be shown a form to set up your root admin account. Fill it in.
* See an "__It works!__" page? Great! Now go to `/admin` and use the details you supplied to log in to the Iris administration system.

*Now your site is up and running you can read the other guides to start customising it.*