<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Embedding menus in a theme](#embedding-menus-in-a-theme)
- [Theming menus](#theming-menus)
- [Registering and populating a menu in code](#registering-and-populating-a-menu-in-code)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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

### Registering and populating a menu in code

The menu module provides `registerMenu` and `registerMenuLink` functions that allow modules to create menus and add links to them.

Links may be added to the top level of a menu, or nested under an existing link as a submenu. Links are attached to a parent link based on the **URL path** of the parent link.

`registerMenu` takes the (internally used) name of the menu to create.

```javascript
// Create a new menu called "people"

iris.modules.menu.globals.registerMenu("people");
```

`registerMenuLink` takes the following parameters

* the name of the menu to add this link to
* (optional) the URL path of the **parent link** if adding a submenu
* the URL path that this link should point to
* the title of the link
* the weight of the menu item; lower weights are sorted higher in the menu when rendering

As an example:

```javascript
// Add "John Smith" to the people menu

iris.modules.menu.globals.registerMenuLink('people', null, '/profiles/jsmith', 'John Smith', 1);
```
