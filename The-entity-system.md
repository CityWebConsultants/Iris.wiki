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

### Adding settings to a field type

If you wish to store settings for a field you need to register these settings. Field settings cover things such as a list of options for a select field, max length for a text field and allowed text formats for a long text field.

These settings will appear for every field of this type. There are also widgets (see below) you can use for choosing specific settings for how the field appears on the edit form.

The settings form for a field is the schema section of a JSONForm (see forms documentation and the JSONForm documentation itself for more information). You can fill this form out and change it by using the `hook_form_render_field_settings` Iris hook.

Here's an example for the form for the select field that allows users to pick a list of options.

```

iris.modules.entityUI.registerHook("hook_form_render_field_settings_select", 0, function (thisHook, data) {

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

  thisHook.finish(true, data);

});

```

### Changing how a field form is displayed

To change the way the entity edit form displays all fields of a type (though this can be overridden by more specific field form widgets - see below) use the hook_entity_field_fieldType_form . This gets two values in its thisHook constants object:

* `thishook.const.value` - The value of the field if already set (say on an entity edit form)
* `thisHook.const.fieldSettings` - The settings saved for the field on that entity type, defined using `hook_form_render_field_settings`.

Here's an example from the select field:

```javascript

iris.modules.entity.registerHook("hook_entity_field_fieldType_form__select", 0, function (thisHook, data) {

  var value = thisHook.const.value;
  var fieldSettings = thisHook.const.fieldSettings;

  data = {
    "type": "text",
    title: fieldSettings.label,
    "description": fieldSettings.description,
    "default": value,
    "enum": fieldSettings.settings.options
  }

  thisHook.finish(true, data);

});

```

### Registering edit form widgets for a field type

A module can register optional widgets for a field type that can be added to an entity type to override the way the field displays on the edit form.

To define a widget type and settings for it, use the iris.modules.entity.globals.registerFieldWidget function. This takes the name of the field you wish to attach the widget to, the name of the widget itself and a JSONform schema for the widget's settings.

```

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

```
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

* hook_entity_field_widget_save__
* hook_entity_field_fieldType_save__
* hook_entity_field_fieldType_save__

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

iris.hook("hook_entity_fetch", req.authPass, null, {
      queryList: [{
        entities: ["page"],
        queries: [{
          field: 'eid',
          operator: 'IS',
          value: 5
        }]
      }]
    }).then(function (result) { 

	// Do something with the result
```

Each viewed entity is passed through entity view hooks which can be used for stripping out certain fields or changing the way the entity is viewed.

### Hooks called when viewing an entity

* `hook_entity_view`
* `hook_entity_view__entityTypeName`
* `hook_entity_view_bulk` (this receives all the entities being viewed together rather than each individually and can be used for advanced sorting)