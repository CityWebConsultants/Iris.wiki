## Objective

In this tutorial we're going to define a new entity type called `microblog` but we're not going to just do it through the admin system, we're going to include it directly in our module so anyone enabling the module will get access to the entity type.

## Create an entity type using the admin system

Although you can manually write out the database schema that the microblog will use, it might be easier to use the administration forms to create it. 

Go to the `entities` page in the `structure` section of the admin toolbar and create a new entity type called `microblog`. Give it an optional description. Add a `Textfield` called `content` and give `authenticated` users access to it.

Done? Now find the configurations folder of your site and the `entity` folder within it (this is where the entity system stores any configuration you make in the administration user interface). The path to the folder should be something like `home/sites/mysite/configurations/entity`.  If everything's worked you should find a file called `microblog.json` in there.

Its contents will look something like:

```json

{
  "fields": {
    "content": {
      "fieldType": "Textfield",
      "label": "content",
      "description": "Content of a microblog",
      "permissions": ["anonymous", "authenticated"],
      "unique": false,
      "weight": "0",
      "machineName": "content"
    }
  },
  "entityTypeName": "microblog",
  "entityTypeDescription": "A single microblog post"
}


```

## Include the entity type with your module

Move the file (or cut its contents and delete it) into a folder within your `microblog` module called `schema`. So inside `home/sites/mysite/modules/microblog/schema` you should have a file called `microblog.json` with the same contents as above.

Restart the server and your module will automatically import the schema for use.

## Making a form to post blogs with

You can now create blogs directly through the admin system but you probably don't want users to have to do that. Let's create a simple microblog creation form we can include in your template.

### Hooking into the form system to render a form

As soon as you enabled your module a server side object called `iris.modules.microblog` was automatically added to the system. We're going to use this to register a hook that tells the form system how to display your form.

Here's the code for this:

```javascript

iris.modules.microblog.registerHook("hook_form_render_microblog", 0, function (thisHook, data) {

  data.schema.content = {
    type: "text"
  }

  thisHook.finish(true, data);


});

```

`iris.modules.microblog.registerHook` is used to register the `hook_form_render` hook for a form called `microblog`. It is given a weight/rank of `0` meaning it'll probably be executed first in the chain (in case other hooks want to extend the same form).

The hook's callback function gets two parameters, one is information and functions of the hook system itself and the current hook chain, the other is a data object that is passed between hooks in an event chain. See the hook system documentation for more information.

All we're doing in this hook is saying that if the form system requests a form called `microblog` we're going to create a form that has one content text field. Forms in Iris are generated using a system called JSONform which has in-depth documentation on the types of forms you can create. [Read the JSONForm documentation if you want to know more](https://github.com/joshfire/jsonform/wiki).

Finally we finish the hook with the data object we have extended. This is an essential part. Hooks always need to be finished otherwise they will never complete.

### Attaching a submit handler to the form

A form without a submit handler is fairly pointless as you probably want the form to do something, in this case create microblog entities. Let's create a form submit handler that does that.

Here's the code we're going to use, also put in `microblog.js`.

```javascript

iris.modules.microblog.registerHook("hook_form_submit_microblog", 0, function (thisHook, data) {

  iris.hook("hook_entity_create", thisHook.authPass, {
    entityType: "microblog",
    content: thisHook.const.params.content
  }).then(function (success) {

    thisHook.finish(true, data);

  })

});

```

This hook `hook_form_submit_microblog` is similar to the other hook, but inside is actually calling another hook itself, not registering a hook but triggering a chain of hooks that create, if possible, an entity. This `iris.hook` function takes the following parameters:

* The hook being called, `hook_entity_create`
* The authPass of the user that the hook should be called with. This does things like check permissions (see if people are actually allowed to add microblogs) and add the right author to the created entity.
* An object of properties to be passed through to the hook, in this case the content of the submitted form's content form field, stored with the rest of the fields if any exist in `thisHook.const.params` and the `entityType` being created, in this case `microblog`.

Once this hook succeeds the hook can be marked as done, i.e the form submission is complete. Use `thisHook.finish(true, data)` for this, passing a data object along (we've not used this this time but it could be useful for other hooks to use in future extensions).

Restart the server to register these form handlers.

And we're done. We have a form registered and a submit handler for it. 

We now need to add the form to a page.

### Adding the form to a page

For this step you're going to need to either use the `base` theme or have created a theme in your site (see separate tutorial). The reason for this is the form system needs to add various styles and scripts to a page and you need to tell it where to put them. This is all done with the  `[[[tags headTags]]]` embed code. Create an `html.html` wrapper template (you might recall we put `html` in the wrapper template parameter when we registered the submit handler). And in it put something simple like:

```HTML

<!doctype HTML>
<html>
<head>
[[[tags headTags]]]
</head>
<body>
[[[MAINCONTENT]]]
</body>
</html>
```

That should allow any necessary scripts to be loaded in. You can skip this step if you already have a theme with a wrapper template.

Now go into your `microblog.html` file inside your module and simply add `[[[form microblog]]]` to where you want the form to display.

If you refresh the page you should see the form. Use it, go to the `entities` section of the admin system and the `microblog` entities list (`view content`) and you should see your new microblogs!