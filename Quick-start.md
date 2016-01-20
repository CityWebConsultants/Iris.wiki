<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Step 1 - Install Iris](#step-1---install-iris)
- [Step 2 - Set up a site](#step-2---set-up-a-site)
- [Run the site](#run-the-site)
- [Set up your first user account and log in.](#set-up-your-first-user-account-and-log-in)
- [Enable some modules](#enable-some-modules)
- [Create a page](#create-a-page)
  - [A quick look at permissions](#a-quick-look-at-permissions)
  - [Text filters](#text-filters)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This guide will walk you through the set up of an Iris site. It should get you up and running quickly but reading the full documentation will explain what is going on in which step and how you can customise this site.

## Step 1 - Install Iris

* Install Node.js and set up an instance of MongoDB.
* Clone or download the Iris repository from https://github.com/CityWebConsultants/Iris
* Run `NPM install` to install Iris' dependencies.

## Step 2 - Set up a site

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

## Run the site

* Navigate back to the root Iris directory and run `iris.js` with Node.js and pass in the name of your site as a parameter. You can also pass in additional parameters for anything that's in `settings.json` to override those settings.

```
node iris.js site=mysite
```

* If everything's working you should be shown a message in your console showing you which port Iris is running on. It'll be the one in your `settings.json` file (unless you added a port parameter).
* Navigate to the port in your browser on the server you're running on. For example `localhost:4000`

## Set up your first user account and log in.

* You'll be shown a form to set up your root admin account. Fill it in.
* See an "__It works!__" page? Great! Now go to `/admin` and use the details you supplied to log in to the Iris administration system.

## Enable some modules

* To get the most out of Iris, head over to the modules page in the admin section and enable some modules. Tick the following and hit save:
    * Blocks
    * Page
    * Ckeditor
    * Regions
    * Lists

## Create a page

* Go to the __entities__ page in the admin toolbar and hit the little arrow next to view content on the right of the page entity type. Select __Create new__.
* Add a title, some body text (keep it to plain text for now, we'll move onto supporting HTML in a second) a body class for CSS if you want and then finally a path `/` is the home page so let's use that.
* Save the entity.
* Navigate to your home page and you should see the content you created.

### A quick look at permissions

* Head over to the permissions section in the admin toolbar. Scroll down to where it says "__can view any page__". That's your permission for viewing pages. Disable it for anonymous users and anonymous users won't be able to see the page you've created. There are field specific permissions as well but that's for the advanced documentation.

### Text filters

* By default, any HTML you put in to the body field of your page will be stripped out. You probably want to allow a few tags.
* Head over to the text filters screen.
* 