## Objective

In this tutorial you'll create an Iris module for your microblogging application that serves a page that only authenticated users can access.

## Make a module

In your site's folder (`home/sites/mysite` for example) create a `modules` folder and in it another folder called `microblog`. 

Inside the `microblog` folder, create a file called `microblog.iris.module`. This is the JSON configuration file for your module. It is used to set a name and description for your module (to tell people what it is and what it does), list any other modules that need to be installed for the module to work.

Put the following simple config inside `microblog.iris.module`:

```JSON
{
"name": "Microblog timeline",
"description": "A live updating microblog timeline",
"rank": 0
} 


```

You could go over to the modules administration page and enable this module straight away but it won't do anything at the moment. Let's add another file to get started. Add a `microblog.js` file to the root of your `microblog` directory. This needs to be named the same thing as your directory so make sure you change this if you change the name of the directory.

## Making server side changes to a module

The `microblog.js` file is run on the server side and, because of how node.js works, will need a server restart every time it is changed. The admin toolbar provides a quick `restart` form for this. Don't worry, Iris keeps all sessions active so you won't be logged out when you restart.

## Enable the module and add a route

Go to the modules page in the admin toolbar and find your new `microblog` module. Enable it. The server will restart automatically and your module will run/initialise any code in `microblog.js`.

Let's add some code to `microblog.js` to make it actually do something.

Let's make the home page of the site show a template where you'll show your microblogging application.

In `microblog.js` add a route by using the iris.route function. If you've ever used Express.js this is simply a wrapper around Express routes with a few extra parameters. If it's all new to you, don't worry! The page request will be an HTTP GET request so we're going to use `iris.route.get`.

Put the following code into `microblog.js`:

```javascript

iris.route.get("/", function (req, res) {

  iris.modules.frontend.globals.parseTemplateFile(["microblog"], ['html'], {}, req.authPass, req).then(function (success) {

    res.send(success)

  }, function (fail) {

    iris.log("error", fail);

    res.status(500).send("Something went wrong");

  })

})

```

Let's step through what this is doing.

* `iris.route.get` is the HTTP handler
* The path `"/"` , used as the first parameter is the path you want to attach the route to, in this case the site's home page.
* The function is the Express HTTP callback function for the route. It gets two parameters, `req` which contains information about the request that has come in and `res` which is the response you're going to be sending back.
* `iris.modules.frontend.globals.parseTemplateFile` is a function in the Iris `frontend` module that allows you to get a template and parse it through the Iris rendering system. It takes five parameters.
 * An array of which words to search for in the template name. `microblog` means it will just search for `microblog.html`.
 * An array of which words to search for in the wrapper template name. `HTML` will do. This will find `html.html`.
 * Any parameters you want to pass through to the template. None in this case.
 * The `authPass` of the user making the request (this is stored in `req.authPass` for you to use) - it contains things like roles and the user's ID.
 * The `req` object itself. The template itself reads this to get things like the url. It's optional but is good to send through.
* `iris.modules.frontend.globals.parseTemplateFile` returns a JavaScript promise (the `.then` part and function) that gets the returned HTML from the template once it's passed.
* The `res.send(template)` sends the returned template.
* The fail handler after the first promise handler is what happens when the template isn't found or something goes wrong with the template. It's not essential but you should put this in to actually finish the request with an error if something goes wrong. We're ending it with a HTTP status of 500 (Internal server error) and a message. We're also using `iris.log` to save an error message about this to the logs page. This will be helpful for debugging errors.

Restart the server to activate the route.

## Add a template to your module

You've made a route but there's no file called `microblog.html` anywhere so it will fail. Let's fix that.

In your module's directory create a folder called `templates` and in it put a file called `microblog.html`. Put `hello world` inside it just to have something to see that it works. You don't have to restart your server when making changes to template files so simply visit the home url of your site and you should see whatever you put in `microblog.html`.

Any templates in an enabled module's templates folder will be added to Iris's theme lookup. You could overwrite `microblog.html` by putting a file with the same name in an active theme, allowing people to override the template created by your module.

### Creating a permission so that only authenticated users can see the page

#### Registering the permission

We want only logged in users to be able to see our microblogging site so let's restrict the route to a specific permission.

Let's first create a new permission by using the `auth` module's `registerPermission` function.

```JavaScript

iris.modules.auth.globals.registerPermission("can microblog", "microblog");

```

The first parameter to this is the name of the permission. The second is an optional category.

Add the above code to `microblog.js` and restart the server.

Once the server has restarted go to `permissions` over in the `user` tab of the admin toolbar. Find your permission and tick the box that says `authenticated`.

#### Adding the permission to the route

Iris routes have an optional options object that allows you to do things like permissions and add routes to menus. Inside the route we created add an object after the first path parameter (the `"/"`). Inside it add a permissions property and give it an array containing the string `"can microblog"`.

It should now look like:

```javascript

iris.route.get("/", {
  permissions: ["can microblog"]
}, function (req, res) {

  iris.modules.frontend.globals.parseTemplateFile(["microblog"], ['html'], {}, req.authPass, req).then(function (success) {

    res.send(success)

  }, function (fail) {

    iris.log("error", fail);

    res.status(500).send("Something went wrong");

  })

})

```

Save `microblog.js`, restart the server and try to access the page as an anonymous user. You should see an access denied page with a login form. You can make this nicer by adding a `403.html` template to a theme or your module's template folder.  If you want to do this include the code

```
[[[form login]]]
```

on the page so that the login form appears.


