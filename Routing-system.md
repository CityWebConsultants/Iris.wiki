<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Entity paths](#entity-paths)
  - [Automatic system entity paths](#automatic-system-entity-paths)
- [Defining custom REST routes using `iris.route`](#defining-custom-rest-routes-using-irisroute)
    - [Getting a matching route (and its options) for a url using iris.findRoute](#getting-a-matching-route-and-its-options-for-a-url-using-irisfindroute)
- [Intercepting HTTP requests before they are processed by the system](#intercepting-http-requests-before-they-are-processed-by-the-system)
  - [Catching uncaught requests before they hit a 404 not found page with `hook_catch_request`](#catching-uncaught-requests-before-they-hit-a-404-not-found-page-with-hook_catch_request)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Iris' routing system is based on Express, a popular library for Node.js. It handles the loading of entities and error pages, and allows for modules to register new API endpoints and even entirely new pages. Iris entities (see the documentation on the entities system) also have their own routing supporting custom paths (see the section on entity paths below).

The Express application itself can be found inside the `iris.app` object. This documentation will not cover express routing as the Express documentation is a better source for this. It will only cover the specific Iris implementations.

## Entity paths

Any entity with a field with a system name of "path" will automatically use this as a URL path. The `page` entity type in the pages module for example provides this field. Entering a path of `/hello/world` will make the entity visible at `/hello/world`.

### Automatic system entity paths

Any entity, if the user viewing it has the right permissions (see authentication documentation), can be viewed at a special system url that never changes. This is always in the format `/entityType/entityID`. If a custom path (see above) has been set for an entity, this system path will redirect to it.

## Defining custom REST routes using `iris.route`

To define a custom REST endpoint or page, use the `iris.route` method. This is very similar to calling something like `iris.app.get` via express (being a wrapper for these methods) 

iris.route.`method` (method is get, post or any valid HTTP method supported by express) takes four parameters, two of which are optional.

* The express path for the route - eg `/blog/:title` - See the Express documentation for valid routes.
* An optional options object (more on this later) which stores any additional information about a route.
* A callback function that provides a request, response and next function (see express documentation for information as the implementation is identical)
* An optional weight. This allows you to override a route that was set by another module in your custom module by providing a higher weight.

Here's an example of a route. The permissions property passed through to the route will automatically be checked when a user accesses the route. If they don't have all the listed permissions they will be denied access.

```javascript

iris.route.get("/mypage", {
  "permissions": ["Can view any page"]
}, function (req, res) {

// Do something using the request and response
 
});


```

Routes are stored in the `iris.routes` object. The current route is also added as req.irisRoute in the HTTP request object.

#### Getting a matching route (and its options) for a url using iris.findRoute

iris.findroute lets you pass in a url and a method ("get", "post" etc) and it will find the matching Iris route if one is defined.

For example

```javascript
var route = iris.findRoute("/hello");

// route.options would provide the options defined in the route if one is found.

```

## Intercepting HTTP requests before they are processed by the system

The `hook_request_intercept` hook fires as soon as any request hits the system. You can optionally use it to act on every request before it is passed through to the rest of the system, or perhaps stop it from being passed to the rest of the system.

In its thisHook.const object it gets the full HTTP request and response objects.

Here's an example for blocking certain IP addresses from accessing the site.

```javascript

iris.modules.blocklist.globals = {

  "blockedIPs": [] // Array of IPs to go here.

}

iris.modules.blocklist.registerHook("hook_request_intercept", 0, function (thisHook, data) {

  var req = thisHook.const.req;

  var ip = req.headers['x-forwarded-for'] || req.connection.remoteAddress;

  if (iris.modules.blocklist.globals.blockedIPs.indexOf(ip) !== -1) {

    iris.log("info", "Blocked IP " + ip + " tried to access url " + thisHook.const.req.url);

    thisHook.finish(false, "Blocked");

  } else {

    thisHook.finish(true, data);

  }


});

```

### Catching uncaught requests before they hit a 404 not found page with `hook_catch_request`

The `hook_catch_request` hook fires if a request for a URL has passed through the whole system but has not been caught by any handler. In its thisHook.const object it gets the full HTTP request and response objects.

The data object passed into the pass for this hook is a callback function (provided the request and response object as variables) that determines what happens to the request.

```javascript

iris.modules.mymodule.registerHook("hook_catch_request", 0, function(thisHook, data){

    if(req.url === "/hello"){

        data = function(req, res){

        res.send("Hello back");

        }

   }

 thisHook.finish(true, data);
   
}

```