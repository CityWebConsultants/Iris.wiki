<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->



- [Set up a site](#set-up-a-site)
- [Run the site](#run-the-site)
- [Set up your first user account and log in.](#set-up-your-first-user-account-and-log-in)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This guide will walk you through the installation of an Iris site. Further guides will deal with the functionality of this site.

## System requirements

Iris runs on Node.js so you'll need the latest version of that installed (6.0 at the time of writing). Iris was created and tested on Windows, Linux and OSX systems so hopefully it will work on your setup. Put in an issue in the issue queue if it doesn't.

## Set up a site

* Install the latest version of Node.js
* Create a working directory
* Install iris via npm inside the new project directory

```
npm install irisjs
```

* Create a launch file in the root of the project. Call it something like `mysite.js`. In this file, require the `irisjs` module and pass in some configuration options (see below for these). For example:

```JavaScript

var config = {
  "sitePath": "/mysite",
  "port": 4000,
  "dbEngine": "nedb",
  "siteEmail": "you@yoursite.org",
  "max_file_size": 10
}

require("irisjs")(config);
```

### Config options

* `sitePath` (string) - where your configuration and templates will go. Example `"/mysite"` 
* `port` (number) - the port the site will run on.
* `https` (true/false) - using SSL?
* `https_key` (string) - path to HTTPS certificate key
* `https_cert` (string) - path to HTTPS certificate
* `dbEngine` (string) - which database engine you want to use. Currently `nedb` or `mongodb`
* `db_server` (string) - If using MongoDB DB engine, where is the MongoDB database running?
* `db_port` (number) - If using MongoDB, which port is the database running on?
* `db_name` (string) - If using MongoDB what do you want the database name to be?
* `siteEmail` (string) - Default email address for the site to send emails from
* `max_file_size` (number) - Max number of megabytes you want file fields to accept

## Run the site

Run your site file using node.js:

```
node mysite.js
```

* If everything's working you should be shown a message in your console showing you which port Iris is running on.
* Navigate to the port in your browser on the server you're running on. For example `localhost:4000`

## Set up your first user account and log in.

* You'll be shown a form to set up your root admin account and pick an installation type. It's recommended to start with the `standard` installation profile.
* You'll be able to log into your administrator account at `/admin`

*Now your site is up and running you can read the other guides to start customising it.*