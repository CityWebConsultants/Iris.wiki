## Objective

In this tutorial we're going to use the Iris entity embeds and template includes to add a sidebar of past blogs to the blog site we created.

## Including a sub template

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

Create a file called `sidebar__blog.html` (`sidebar.html` would work too but let's be more specific). Put some placeholder HTML in it to test it works and refresh your page blog's page. You should see the content embedded in the `#sidebar` container you made above.

## Using entity embeds to fetch all blog entities into the sidebar

We're going to use Iris's entity fetch system to fetch a list of blogs linked to the blog entry. In your `sidebar__blog.html` file put in the following code:

```HTML

[[[entity blogList,{"entities":["blog"]}]]]

{{#if blogList}}
<h2>List of blogs</h2>
<ul>
{{#each blogList}}

<li><a href="{{this.path}}">{{this.title}}</a></li>

{{/each}}
</ul>
{{/if}}

```

Let's step through this line by line.

* `[[[entity blogList,{"entities:["blog"]}]]]` fetches entities of type blog into a variable called blogList. This variable is then made available to Handlebars. All entity permissions and formatting functions are run through on the server side so you'll never show something you don't want the user to see here.
* The `{{#if blogList}}` wrapper checks if there are any entities in the blogList. If there aren't you don't want to show the "list of blogs" header so that's wrapped inside this condition.
* The each block uses Handlebars to loop over all the blog entities in the blogList variable and put their title and link into an HTML list.

Entity embeds can do much more than simply fetch all entities of a type. You can sort, filter, limit and offset the queries, all inline in `[[[entity ...]]]` embeds. [Read the entity fetch documentation for more information](https://github.com/CityWebConsultants/Iris/wiki/Entity-system#entity-fetch-embeds).
