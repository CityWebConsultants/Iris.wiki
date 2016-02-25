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

iris.modules.auth.globals.registerPermission("can microblog", "microblog");

iris.modules.microblog.registerHook("hook_form_render_microblog", 0, function (thisHook, data) {

  data.schema.content = {
    type: "text"
  }

  thisHook.finish(true, data);


});

```

