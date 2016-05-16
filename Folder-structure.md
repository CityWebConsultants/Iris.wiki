<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

  - [Directory structure diagram](#directory-structure-diagram)
- [Explanation of directory structure](#explanation-of-directory-structure)
  - [iris_core](#iris_core)
  - [node_modules](#node_modules)
  - [Home directory](#home-directory)
    - [Site folders](#site-folders)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Directory structure diagram

```
root
├─── node_modules (where npm modules (such as Iris) are installed
├─── package.json with project information 
├─── launch file (requiring irisjs and passing in site configuration) 
└───mysite
    ├───configurations (live configuration data stored by Iris modules currently used by site)   
    ├───staging (configuration data can be exported into this folder and imported into a site for deployment)
    ├───files (files uploaded via Iris are stored here - images etc)
    ├───logs 
    ├───static (access via baseURL + /filename)
    ├───modules (site level)
    │     └───mymodule
    │         ├───static (access via baseURL + /themes/modules/mymodule/filename)
    │         └───templates
    └───themes
        └───mytheme
            ├───static (access via baseURL + /themes/mytheme/filename if theme enabled)
            └───templates
```
