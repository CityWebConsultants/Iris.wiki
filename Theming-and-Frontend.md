### The `[[[tags TAGNAME]]]` variable

Iris modules, particularly those who do things on the client side, may need JavaScript libraries, CSS or META tags to be embedded into the page. Use the iris_tags embed code in your theme to put in tags placed in named tag categories.

Out of the box Iris comes with the following two tags categories.

* `[[[tags headTags]]]` - Place this in the HEAD of your wrapper HTML template.
* `[[[tags bodyTags]]]` - Place this in the bottom of the BODY section of your wrapper HTML template.

If you wish to check what tags are in these categories you can look the {{tags}} Handlebars object. For example you could use something like the following to place jQuery on a page that doesn't include it:

```

{{#unless tags.headTags.jQuery}}
  <script src="/modules/admin_ui/jsonform/deps/jquery.min.js"></script>
{{/unless}}

```

## Menus

Menus are lists of links and sublinks that can be used for navigating through your site.

To create a menu, go to the menu interface in the structure section of the administration toolbar.

Hit edit next to an existing menu or create a new one by selecting the create new menu button.

### Embedding menus in a theme

To embed a menu in the theme either use a menu block if the menu block module is enabled or use a menu embed template in an HTML template:

```
[[[menu menuname]]]
```

### Theming menus

The default menu.html template can be found in the menu module's template folder. iris_core/modules/core/menu/templates/menu.html

This can be overridden by a theme or module (for more information look at the template naming and lookup documentation).

The menu template lookup also takes an additional parameter of the menu name so you can create a template for a specific menu using menu_menuname.html
