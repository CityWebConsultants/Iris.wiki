## Objective

In this tutorial we're going to use the `angular live load` module to load a live list of microblog entities onto the page. Ready for anyone to read them.

## Enable the Angular live load module

The Angular live load module uses `angular.js` and `socket.io` to live update entities in a template as soon as they are added or updated. Let's enable it. It'll automatically add it's required JavaScript to the `[[[tags headTags]]]` tag when needed so make sure this is in your page. If your microblog form shows up everything should be fine.

## Add an entity fetch template to your template

The Iris entity fetch embed system can be used to quickly load in some entities (with specific filters and sorts if needed) while checking things like the permission system to see if they can be viewed.

Put `[[[entity microblog,timeline]]]` somewhere in your template. Below the form makes sense.

This will load any microblog entities into the `timeline` template variable. We could use Handlebars to render this (and you could use this as a JavaScript-less fallback), but as we want it to live update we're going to jump straight into using an Angular template.