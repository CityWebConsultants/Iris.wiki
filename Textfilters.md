The textfilters module allows you to permit only certain HTML and attributes to appear when a specific field on an entity is viewed.

It currently applies only to long text fields such as the body of a page.

To use it, enable the `textfilters` module and navigate to the textfilters tab in the administration toolbar.

Create a new text filter, give it a name and add a list of comma separated HTML elements you wish to allow. Do the same for HTML attributes For example:

```
strong, li, em, p, br
```

```
href, style, class, id
```

Save the filter and head over to the `manage fields` screen of an entity type that has a field of type `Longtext`. Edit the long text field and under text filters select the filter you wish to use.

The field will automatically be filtered according to your filter's settings when it is viewed either via the API or via an Iris page.