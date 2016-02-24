## Objective

In this tutorial we're going to use the block and region system to add a footer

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

Head over to your wrapper HTML template and add in `[[[region footer]]]` somewhere in the foot of the template after the `[[[MAINCONTENT]]]` embed. Put it inside a `<footer>` HTML element if you want.

## Create a HTML footer block

Go to the `blocks` tab in the `structure` section of the administration toolbar. If you enabled the `custom block` module you should see it as an option in the create new block form on this page.

Hit submit on the form and you will be taken to a new page where you can create your custom footer block. Thanks to the `ckeditor` module there should be a formatted text area for you to use.

Give the block a title like `footerblock` and put in some formatted text.

## Add the block to the `footer` region

Head to the `regions` page in the `structure` section of the administration toolbar. You should see a list of the regions in your theme: header, sidebar and footer in this case. Go to the footer section and in the drop down menu select, `footerblock`, the custom block you created. If you created multiple blocks you could add them to the same region.

### Listing on which page a block should be visible

The `path visibility` section of the regions form allows you to specify which url paths you wish the block to be visible on if the region is loaded in the template for that url path.

Put in `*` to make the block visible anywhere. Complex url patterns are available for you to use here but are beyond the scope of this tutorial. See the documentation linked to from the path visibility form field itself.

## Embedding sidebar blocks in the custom sidebar we made earlier

You might want to show extra blocks aside from your list of blogs in the `sidebar__blog.html` template you made earlier. Simply go to the top of that template and add in `[[[region sidebar]]]` to make the sidebar blocks available.

## Using template overrides to customise how a region is output to the page

When outputting a region, Iris looks for a file called `region.html` which is found in the regions module. Before it jumps to this template however, it checks if there is a more specific template (much like the entity templates we used in the previous tutorials). In the case of your footer this would be `region__footer.html`.

As mentioned in the theming tutorial, Iris first looks for templates provided by core modules, then custom modules and finally the currently active theme. If it finds a relevant template in the active theme it'll use that as that folder takes top priority.

Copy the `region.html` file over in the `regions` module's templates folder (pasted for you below) into a `region__footer.html` file in your theme's template folder. You could also make a general `region.html` override in your theme which would override the template for all regions.

```

{{#each blocks}}

{{{this}}}

{{/each}}

```

As you can see the template simply loops over all the blocks in the region and puts in their HTML. In your override template you can do things like add extra classes and wrapper elements to make designing your footer easier.