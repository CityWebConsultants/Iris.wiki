## Objective

In this tutorial we're going to use the `angular live load` module to load a live list of microblog entities onto the page. Ready for anyone to read them.

## Enable the Angular live load module

The Angular live load module uses `angular.js` and `socket.io` to live update entities in a template as soon as they are added or updated. Let's enable it. It'll automatically add it's required JavaScript to the `[[[tags headTags]]]` tag when needed so make sure this is in your page. If your microblog form shows up everything should be fine.

## Add an entity fetch template to your template

The Iris entity fetch embed system can be used to quickly load in some entities (with specific filters and sorts if needed) while checking things like the permission system to see if they can be viewed.

Put `[[[entity microblog,timeline,null,null,eid|desc]]]` somewhere in your template. Below the form makes sense.

This will load any microblog entities into the `timeline` template variable. The second and third parameters are used for filtering and limiting but are not needed here so just pass null. The final parameter is the sort which we're going to want to reverse from the normal ascending entity ID order to make the newest ones appear first.

We could use Handlebars to render the `timeline` variable (and you could use this as a JavaScript-less fallback), but as we want it to live update we're going to jump straight into using an Angular template.

## Putting in the Angular code and escaping Angular's curly brackets so they don't clash with Handlebars

Angular uses curly brackets for templating. Unfortunately, so does Handlebars. You could get around this by registering custom delimeters to use instead of `{{` but it's better to just wrap everything in the `{{{{iris_handlebars_ignore}}}}` helper that ignores anything within it. That way you can use Angular as Angular was intended, with curly brackets.

Here's our Angular HTML template code. Insert this into your template where you want the timeline to go. We've also included the entity embed and the form in case you haven't already included them. It'll give you a nice picture of the full template (remember you still need a wrapper `html.html` template to load in the scripts needed for the page to work.

```HTML

[[[form microblog]]]

[[[entity microblog,timeline,null,null,eid|desc]]]

{{{{iris_handlebars_ignore}}}}

    <ul ng-controller="iris-template" ng-iris-template="timeline">

        <li ng-repeat="post in timeline">
        {{post.content}}
        </li>

    </ul>

{{{{/iris_handlebars_ignore}}}}


```

Done! You've got a live updating timeline (any post you make will automatically update on other people's browsers without them needing to refresh the page).

Let's go through what's happening in the Angular template.

The `ng-controller="iris-template"` attribute is used to tell Angular that we're using the `angular_live_load` module's entity template loader. `ng-iris-template="timeline"` tells this element to use the `timeline` variable we're using.

The rest is just a simple Angular repeat of all the timeline posts listing their content. Look at the Angular.js documentation for more information on templating. The `timeline` scope variable will automatically be updated every time a new microblog is added so the timeline will live update.