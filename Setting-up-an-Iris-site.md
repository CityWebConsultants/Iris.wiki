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

* Within your Iris folder, go to the `home` directory. Inside it you should find a `sites` folder. Step inside it.
* A `default` site comes with Iris. Copy this directory into a new folder named after the site you want to launch. Lower-case letters and underscores only please. Let's proceed imagining you have named the folder `mysite`. Whenever `mysite` appears below, swap it out for your site name.
* Inside the `mysite` folder you will find a `settings.json` file. Edit it.
* Here's some information about what you should fill in: 
    * __port__: The port the Node.JS web server runs on. (80 or 3000 for example)
    * __https__: set to true or false depending on whether the site is running on HTTPS.
    * __https_key__: System path to the SSL key if HTTPS mode is on.
    * __https_cert__: System path to the SSL certificate if HTTPS mode is on.
    * __db_server__: the server hosting the database (localhost for example).
    * __db_port__: The MongoDB database port (27017 for example).
    * __db_name__: The name of the MongoDB database used for this application.
    * __db_username__: The username (if relevant) to be used when connecting to the database.
    * __db_password__: The password (if relevant) to be used when connecting to the database.

These variables are all available on the server side via `iris.config`. You can also override any of them when launching Iris on the command line (see launch instructions).

## Run the site

* Navigate back to the root Iris directory and run `iris.js` with Node.js and pass in the name of your site as a parameter. Note: You can also pass in additional parameters for anything that's in `settings.json` to override those settings.

```
node iris.js site=mysite
```

* If everything's working you should be shown a message in your console showing you which port Iris is running on. It'll be the one in your `settings.json` file (unless you added a port parameter).
* Navigate to the port in your browser on the server you're running on. For example `localhost:4000`

## Set up your first user account and log in.

* You'll be shown a form to set up your root admin account. Fill it in.
* See an "__It works!__" page? Great! Now go to `/admin` and use the details you supplied to log in to the Iris administration system.

*Now your site is up and running you can read the other guides to start customising it.*