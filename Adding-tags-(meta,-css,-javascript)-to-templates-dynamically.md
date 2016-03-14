<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Adding a tag to a tags container](#adding-a-tag-to-a-tags-container)
- [Excluding tags from a tag container](#excluding-tags-from-a-tag-container)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Iris modules, particularly those who do things on the client side, may need JavaScript libraries, CSS or META tags to be embedded into the page. 

Tags are registered by being placed in categories.

Use the `[[[tags __]]]` iris embed code in your theme to put in tags placed in named tag categories.

Out of the box Iris comes with the following two tags categories.

* `[[[tags headTags]]]` - Place this in the HEAD of your wrapper HTML template.
* `[[[tags bodyTags]]]` - Place this in the bottom of the BODY section of your wrapper HTML template.

## Adding a tag to a tags container

```javascript

// variables is the variables object made available through hooks such as hook_frontend_template_parse or custom ones passed into parseTemplateFile (see theming documentation for more information on these).

variables.tags.headTags["jQuery"] = {
      type: "script",
      attributes: {
        "src": "/modules/forms/jsonform/deps/jquery.min.js"
      },
      rank: 0
    }

// Below is an example of added a css file inside a hook

iris.modules.myModule.registerHook("hook_form_render_entity", 1, function (thisHook, data) {

  thisHook.context.context.tags.headTags['cb-dropdown'] = {
      type: "link",
      attributes: {
        "href": '/themes/' + iris.modules.frontend.globals.activeTheme.name + '/dropdown.css',
        "rel" : "stylesheet"
      },
      rank: 0
  }
}

```

You can make a new tag container by adding it to the `tags` object of the context variables.

## Excluding tags from a tag container

If you wish to exclude a tag from a container, use a - sign followed by the name the tag was defined with. To make this easier, view the output source code of the page with the tags container and you will see comments above each tag stating the name of each tag inside the container.

This is useful when you have, for example, already included jQuery on a page and don't want to use the one provided by a module.

`[[[tags headTags,-jQuery]]]`