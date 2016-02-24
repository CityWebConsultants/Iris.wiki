## Objective

In this tutorial we're going to use the block and region system to add a footer and enhance the sidebar we created in the previous tutorial.

## Enable some modules

Head over to the admin modules page and enable the following modules:

* regions
* blocks
* custom blocks

## Add regions to your theme template

In the second tutorial you created a `mytheme.iris.theme` file with this configuration:

```JSON

{
  "name": "My theme",
  "regions": ["header", "sidebar", "footer"]
}

```

The regions section of this lists which regions are available to your theme.

## Add the footer region to your theme's template

Head over to your wrapper template and add in `[[[region footer]]]` somewhere in the foot of the template after the `[[[MAINCONTENT]]]` embed. Put it inside a `<footer>` HTML element if you want.
