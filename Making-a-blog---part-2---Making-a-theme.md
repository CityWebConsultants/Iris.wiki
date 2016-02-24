## Objective 

After the last tutorial you should have an entity of type `blog`, have created a blog entry and set permissions so people can see the blog. In this guide we're going to create a theme for our blog site.

## Enable some modules

Head over to the admin toolbar's modules tab and enable the following modules:

* Blocks
* Custom blocks
* Regions
 
A theme in Iris is a list of templates and static files such as images, stylesheet files and client side JavaScript files.

We're going to call our theme `mytheme` but you can call it whatever you want, just swap out `mytheme` for your theme's name in this tutorial.

#### The theme directory and the `.iris.theme` file

Navigate to your site's directory (`/home/sites/mysite`) and create a new folder called `themes` if there isn't already one there. Inside the `themes` folder create a folder called `mytheme` and inside that create a file called `mytheme.iris.theme`. This is a JSON file that will hold configuration information about your theme.

In `mytheme.iris.theme` write the following:

```json

{
  "name": "My theme",
  "regions": ["header", "sidebar", "footer"]
}


```

### Enabling the theme

This theme won't do much at the moment but let's enable it to get it working. Head over to the `themes` tab in the admin toolbar and enable `My theme` in the list. Only one theme can be enabled at a time.


