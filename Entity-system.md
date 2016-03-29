<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Entity system structure](#entity-system-structure)
- [Defining field types](#defining-field-types)
  - [Adding settings to a field type](#adding-settings-to-a-field-type)
  - [Changing how a field form is displayed](#changing-how-a-field-form-is-displayed)
  - [Registering edit form widgets for a field type](#registering-edit-form-widgets-for-a-field-type)
- [Defining entity type schema programatically](#defining-entity-type-schema-programatically)
  - [Cascading schemas (adding fields to programatically defined schemas in other modules](#cascading-schemas-adding-fields-to-programatically-defined-schemas-in-other-modules)
- [Step through guide to the hooks called when an entity is edited via the user interface](#step-through-guide-to-the-hooks-called-when-an-entity-is-edited-via-the-user-interface)
  - [Displaying the form](#displaying-the-form)
  - [Saving the entity fields](#saving-the-entity-fields)
  - [Validating and saving the entities themselves](#validating-and-saving-the-entities-themselves)
    - [Access check hooks](#access-check-hooks)
  - [Validating the entity object](#validating-the-entity-object)
  - [Hooks that run once an entity has been created, edited or deleted](#hooks-that-run-once-an-entity-has-been-created-edited-or-deleted)
- [Fetching entities](#fetching-entities)
  - [Hooks called when viewing an entity](#hooks-called-when-viewing-an-entity)
- [Entity fetch embeds](#entity-fetch-embeds)
  - [Using results of entity fetch embeds on the client side](#using-results-of-entity-fetch-embeds-on-the-client-side)
    - [Live updating via websockets](#live-updating-via-websockets)
      - [The angular live load module](#the-angular-live-load-module)
      - [Bypass HTML sanitize in Angular templates](#bypass-html-sanitize-in-angular-templates)
    - [Making/updating queries on the client side](#makingupdating-queries-on-the-client-side)
    - [The entity list update event](#the-entity-list-update-event)
  - [Using Entity Fetch externally](#using-entity-fetch-externally)
- [Creating, editing and deleting entities via the REST API](#creating-editing-and-deleting-entities-via-the-rest-api)
  - [Fetching entities](#fetching-entities-1)
  - [Creating entities](#creating-entities)
  - [Editing entities](#editing-entities)
  - [Deleting entities](#deleting-entities)
- [Making direct database queries](#making-direct-database-queries)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Entity system structure

An entity in Iris is a MongoDB database document that stores a single article, blog post, user or any other thing with fields that you want to store in the 

An entity type is a MongoDB database collection and schema that defines which fields entities of that type should have, for example a blog entity type should have a title and a body text field and perhaps a tags field.

A field type in Iris is something that specifies how the field takes input in edit forms and how it is eventually stored in the database.

A field widget is an optional form that overrides the form for a field on the entity edit form (for example a custom drop down instead of a select field or a CKeditor field instead of a longtext field)

## Defining field types

In most cases you will not need to define new field types as the majority of use cases have already been defined for you by the core system (textfield, boolean, list of booleans, number, list of numbers, long text, select). If you do want to define a new field type in your module, create a file called YOURFIELDNAME.iris.field .  Place this in your module's folder.

The file needs to be in JSON format and takes the form of two properties. It looks like this:

```javascript
{
  "name": "Longtext",
  "type": "String"
}
```

The name is the name that will be displayed to users, it can contain special characters and spaces but when called programatically these will be converted to all lowercase with underscores instead of special characters.

The type is the MongoDB storage type for the field. There are a fixed amount of these which are:

* String
* [String]
* Number
* [Number]
* Boolean
* [Boolean]
* Date
* [Date]

### Adding settings to a field type

If you wish to store settings for a field you need to register these settings. Field settings cover things such as a list of options for a select field, max length for a text field and allowed text formats for a long text field.

These settings will appear for every field of this type. There are also widgets (see below) you can use for choosing specific settings for how the field appears on the edit form.

The settings form for a field is the schema section of a JSONForm (see forms documentation and the JSONForm documentation itself for more information). You can fill this form out and change it by using the `hook_form_render_field_settings` Iris hook.

Here's an example for the form for the select field that allows users to pick a list of options.

```javascript

iris.modules.entityUI.registerHook("hook_form_render_field_settings__select", 0, function (thisHook, data) {

  data.schema.settings = {
    "type": "object",
    "title": "Field settings",
    "properties": {
      "options": {
        "type": "array",
        "title": "List of options",
        "items": {
          "type": "text"
        }
      }
    }
  }

  thisHook.pass(data);

});

```

Complete schema objects, once saved and in use on the system, are also accessible on the server side using the `iris.dbSchemaConfig` object. `iris.dbSchemaConfig.page` would return the page schema.

### Changing how a field form is displayed

To change the way the entity edit form displays all fields of a type (though this can be overridden by more specific field form widgets - see below) use the hook_entity_field_fieldType_form . This gets two values in its thisHook context object:

* `thishook.context.value` - The value of the field if already set (say on an entity edit form)
* `thisHook.context.fieldSettings` - The settings saved for the field on that entity type, defined using `hook_form_render_field_settings`.

Here's an example from the select field:

```javascript

iris.modules.entity.registerHook("hook_entity_field_fieldType_form__select", 0, function (thisHook, data) {

  var value = thisHook.context.value;
  var fieldSettings = thisHook.context.fieldSettings;

  data = {
    "type": "text",
    title: fieldSettings.label,
    "description": fieldSettings.description,
    "default": value,
    "enum": fieldSettings.settings.options
  }

  thisHook.pass(data);

});

```

### Registering edit form widgets for a field type

A module can register optional widgets for a field type that can be added to an entity type to override the way the field displays on the edit form.

To define a widget type and settings for it, use the iris.modules.entity.globals.registerFieldWidget function. This takes the name of the field you wish to attach the widget to, the name of the widget itself and a JSONform schema for the widget's settings.

```javascript

iris.modules.entity.globals.registerFieldWidget("Textfield", "Limited text field!", {
  "limit": {
    "type": "number",
    "title": "Character limit"
  }
});

```
To change the form that is used when this widget field is displayed, use the `hook_entity_field_widget_form__` hook to return a JSONform schema.

## Defining entity type schema programatically

The Entity UI module allows you to create entity types if enabled. As all it creates is a JSON configuration file for the schema, you can put one of these directly in your module to register a entity type schema programatically. Place it in a 'schema' folder.

Here's an example from the user module

```javascript
{
  "entityTypeName": "user",
  "fields": {
    "username": {
      "fieldType": "Textfield",
      "label": "Username",
      "description": "This can be changed",
      "permissions": ["anonymous", "authenticated"]
    },
    "roles": {
      "fieldType": "Multi text field",
      "label": "Roles",
      "description": "What roles does this user have",
      "permissions": []
    },
    "password": {
      "fieldType": "Password",
      "label": "Password",
      "description": "Keep it strong",
      "permissions": []
    }
  }
}
```

### Cascading schemas (adding fields to programatically defined schemas in other modules

To add an extra field to an existing schema programatically, include a schema file with the same entityTypeName in your modules `schema` folder and add any extra fields there. The configurations will automatically be merged into a single schema.

## Step through guide to the hooks called when an entity is edited via the user interface

### Displaying the form

* `hook_form_render_entity` - This presents the entity form itself and calls the other hooks (it shouldn't need to be changed)
* Every field in the entity type's schema is checked to see if it has a widget, if it does `hook_entity_field_widget_form__` is called for it which returns a widget form. If a value is provided (when an entity is being edited) this widget form hook is passed that value for prefilling values.
* If no widget is set for the field, `hook_entity_field_fieldType_form__` is called for the field type to return a form.
* If no widget or fieldtype hook is set for the form, it falls back to hook_entity_field_fieldTypeType_form__ which lands on the default widget for strings, numbers and other base field types.

### Saving the entity fields

When the entity form is saved, each field passes through a validation system similar to the entity form ones above but instead of just the top level one being run, all are run to get the final value that will be passed to be saved in the database.

* hook_entity_field_fieldType_save__
* hook_entity_field_fieldTypeType_save__

These are passed a value and can be used for validation and/or converting the value before it is placed in the database.

### Validating and saving the entities themselves

#### Access check hooks

The following can be used to check access to edit/update/delete and entity of an entity type.

* hook_entity_access_create
* hook_entity_access_create__entityTypeName
* hook_entity_access_edit
* hook_entity_access_edit__entityTypeName
* hook_entity_access_delete
* hook_entity_access_delete__entityTypeName

### Validating the entity object

Once all the field save functions are run, you still have two hooks to use to check everything is OK before the entity is saved in the database.

The first `hook_entity_validate` is called being passed the entity being saved. This is very similar to the following hook, `hook_entity_presave` with the difference that the former is not able to edit the entity it is being passed (only being there to pass or fail validation). The second, hook_entity_presave can make changes and add fields to an entity.

`hook_entity_validate` is also called in a more specific version as `hook_entity_validate__ENTITYTYPE` with the name of your entity. The same applies to `hook_entity_presave`.

### Hooks that run once an entity has been created, edited or deleted

These all run once an entity is already in the database (or in the case of deleted no longer in the database). They can be useful for notifications and are used by the client-side live update websocket system.

* hook_entity_updated
* hook_entity_deleted
* hook_entity_created

## Fetching entities

Iris entities can be fetched programatically using the `hook_entity_fetch` hook. This takes a query object which fetches entities from the database.

```javascript

iris.invokeHook("hook_entity_fetch", req.authPass, null, {
        entities: ["page"],
        queries: [{
          field: 'eid',
          operator: 'IS',
          value: 5
        }],
        sort: {"title":"asc"},
        limit: 5,
        skip: 2


    }).then(function (result) { 

       // Do something with the result
    }, function(err){

       //Do something with the error
    });
```

Each viewed entity is passed through entity view hooks which can be used for stripping out certain fields or changing the way the entity is viewed.

### Hooks called when viewing an entity

* `hook_entity_view`
* `hook_entity_view__entityTypeName`
* `hook_entity_view_bulk` (this receives all the entities being viewed together rather than each individually and can be used for advanced sorting)
* `hook_entity_view_field__`+ field type

## Entity fetch embeds

To embed an entity or list of entities on a page you can use a special Iris embed template which look something like:

```
[[[entity page,myVariable,title|contains|"hello world",5,Title|asc]]]
```

The first parameter is the type of entity you are fetching. Multiple entity types can be specified separated by + signs (page+blog for example).

The second parameter is the name you want to give to the variable that stores the list of fetched entities. Once fetched this variable will be available in Handlebars.

The third parameter is an optional list of conditions (separated by + signs) for whether to fetch the entity. This takes the form of a field followed by a pipe character followed by an operator of the following:

* is
* notis
* contains (for text searches)
* notcontains
* includes (for checking if a list contains an item)
* notincludes

then comes another pipe, followed by the value to check the field and operator against.

The next parameter is a limit of how many items to fetch.

Then comes a sort which takes the form of a field name a pipe character and "asc" for ascending and "desc" for descending.

Going back to the previous example:

```
[[[entity page,myVariable,title|contains|"hello world",5,Title|asc]]]
```

Would make the {{myvariable}} handlebars parameter contain, if they exist, up to 5 pages whose title contains the words "hello world". Only entities a user is allowed to view are displayed, along with only suitable fields.

These are also made available to scripts on the client side - see the section below.

### Using results of entity fetch embeds on the client side

If you want to use any fetched entities on the client side (in Angular or React templates for example) they are automatically made available for you.

After using an entities embed you will find an __iris__ object which contains a fetched sub object.

Within this object you will find a list of the entity fetching variables. For example

iris.fetched.myVariable would contain an array of fetched and sorted entities.

#### Live updating via websockets

If you include the client side socket.io library on your page, whenever this entity list is updated (an entity is deleted, edited, created), the client side variables will automatically update.

##### The angular live load module

Enabling the Angular Live Load module will allow you to use angular.js templating for entities that automatically updates on database changes.

As Angular template notation clashes with handlebars, you will need to wrap your Angular templates in an `{{{{iris_handlebars_ignore}}}}` when using it on an Iris site.

Use HTML elements running "iris-template" controllers and ng-template attributes to load a specific entity fetch variable.

For example:

```HTML

{{{{iris_handlebars_ignore}}}}

<ul ng-controller="iris-template" ng-iris-template="myVariable">

<li ng-repeat="page in data">
{{page.title}}
</li>

</ul>

{{{{/iris_handlebars_ignore}}}}

```

##### Bypass HTML sanitize in Angular templates

This list of page titles will update automatically.

To allow HTML in your template, the angular_live_load module comes with a helper HTML filter.

For example:

```HTML
<div ng-bind-html="page.body | html_filter"></div>

```

#### Making/updating queries on the client side

The `iris.fetchEntities` client side function can be used to fetch entities after the initial page load (or from external websites). Before using it you will need to give the appropriate permissions (can fetch ___ , can view ___ ) to the user on whose behalf the function will be called.

The parameters it takes are:

* The name of the variable you wish to load the entities into
* The query itself.

For example:

```JavaScript

iris.fetchEntities("test", {

    entities: ["page"],
    queries: [{
      "field": "title",
      "operator": "is",
      "value": "Hello"
    }]

  })

```

The query for that variable will be set/updated so this is perfect for creating live search functionality.

#### The entity list update event

"entityListUpdate" fires on the document whenever the status of the entities changes (new ones are fetched/currently loaded ones are updated/deleted). For example:

```javascript

document.addEventListener('entityListUpdate', function (e) {

// Do something
// You can access the actual entities that have been fetched/updated here in
// e.detail.entities

});

```

### Using Entity Fetch externally

The entity module comes with an external script at `YOURSITE/modules/entity/templates.js` which allows the live entity fetching system to be used externally of your site if you allow it to be.

First, visit the permissions screen and allow the entity fetch permissions for the entity types you want to be fetched externally.

You will need to include

```
YOURSITE/modules/entity/templates.js
```

Then include a line of JavaScript to point to where the Iris server itself is. For example:

```

iris.server = http://localhost:4000

```

Once that is done you can use the `iris.fetchEntities` JavaScript function (documented above) to fetch an entity into a variable. You will also need to send a credentials object with your user ID and token with the request. See the authentication API section in the wiki for details.

Live loading via Socket.io and the Angular_live_load script above should work with this implementation if the relevant scripts are included. 

## Creating, editing and deleting entities via the REST API

Iris provides a number of REST API endpoints - GET and POST requests - that are intended to help with automation of working with entities and allow Iris to be integrated with other software.

If the request is coming from an external service you will need to send a credentials object along with your request.

See the section on API authentication in the WIKI.

### Fetching entities

GET `/fetch`

Takes a query and returns as JSON all the found entities. Takes, as GET parameters, the same query object that `hook_entity_fetch` does.

### Creating entities

POST `/entity/create/:type`
where:

* `:type` is the name of the entity type 

Allows for the creation of entities. It takes the same entity object as `hook_entity_create` does.

### Editing entities

POST `/entity/edit/:type/:_id`
where:

* `:type` is the name of the entity type
* `:_id` is the unique entity ID (eid)

Allows for the editing of entities. It takes the same entity object as `hook_entity_edit` does.

### Deleting entities

POST `/entity/delete/:type/:eid`
where:

* `:type` is the name of the entity type
* `:eid` is the unique entity ID (eid)

Allows for deleting entities. It takes the same entity object as `hook_entity_delete`.

## Making direct database queries

If you wish to bypass the entity fetch system on the server side and make direct MongoDB queries you can use the mongoose models stored in the `iris.dbCollections` object.

For example:

```javascript

iris.dbCollections[entityType].find({}).exec(function (err, doc) {

// Do something with the found results

}

```