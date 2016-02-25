## Objective

In this tutorial you'll create an Iris module for your microblogging application that serves a page that only authenticated users can access and adds a `message` entity type programatically.

## Make a module

In your site's folder (`home/sites/mysite` for example) create a `modules` folder and in it another folder called `microblog`. 

Inside the `microblog` folder, create a file called `microblog.iris.module`. This is the JSON configuration file for your module. It is used to set a name and description for your module (to tell people what it is and what it does), list any other modules that need to be installed for the module to work.

Put the following simple config inside `microblog.iris.module`:

```JSON
{
"name": "Microblog timeline",
"description": "A live updating microblog timeline",
"rank": 0
} 


```