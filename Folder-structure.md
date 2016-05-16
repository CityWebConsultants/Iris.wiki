<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Directory structure diagram

```
root
├─── node_modules (where npm modules (such as Iris) are installed
├─── package.json with project information 
├─── launch file (requiring irisjs and passing in site configuration) 
└───mysite
    ├───configurations (live configuration data stored by Iris modules)   
    ├───staging (configuration data for exported/import during deployment)
    ├───files (uploaded files go here)
    ├───logs 
    ├───static (access files/directories via baseURL + /filename)
    ├───modules (site level)
    │     └───mymodule
    │         ├───static (access via baseURL + /themes/modules/mymodule/filename)
    │         └───templates
    └───themes
        └───mytheme
            ├───static (access via baseURL + /themes/mytheme/filename if theme enabled)
            └───templates
```

### Iris core structure (for development and debugging)

```

core iris directory (in node_modules) 
├───modules
│   ├───core (always-enabled modules)
│   └───extra (optional modules enabled per-site)
└───themes
    └───base (default theme)
        ├───static (baseURL + /themes/base/filename if theme enabled)
        └───templates

``