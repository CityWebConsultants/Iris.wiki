## Objective

In this tutorial we're going to use the Iris entity embeds and template includes to add a sidebar of past blogs to the blog site we created.

### Including a sub template using `[[[template ...]]]`

The `[[[template ...]]]` embed code can be used to embed any template you want to use inside your own template. It is a useful way of organising templates so they don't get too big.

It takes one parameter which is the double-underscore separated list of lookup words (see the template lookup section in the previous tutorial).

`[[[template sidebar]]]` would look for a template called sidebar.html . We might however want the option to include a different sidebar on different entity type pages so let's put in an optional entity type variable to this lookup. Go to your wrapper template file and add `[[[template sidebar__{{current.entityType}}]]` in a section somewhere next to the `[[[MAINCONTENT]]]` tag. So your wrapper template looks something like:

```HTML

<!doctype HTML>
<html>
<head>
  <link rel="stylesheet" href="/themes/{{iris_theme}}/base.css">
<title>My blog site - {{current.title}}</title>
[[[tags headTags]]]
</head>
<body>
<main>
[[[MAINCONTENT]]]
</main>
<section id="sidebar">
[[[template sidebar__{{current.entityType}}]]]
</section>
</body>

</html>

```
