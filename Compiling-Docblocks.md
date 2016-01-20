<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Compiling JSDoc blocks](#compiling-jsdoc-blocks)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Compiling JSDoc blocks

1. Install the `jsdoc` module globally using npm:
```
$ sudo npm install -g jsdoc
```
2. Compile the docs with JSDoc using this command in the `iris_core` directory:
```
$ jsdoc -c jsdoc_conf.json -r -d docs
```
 - The -c parameter specifies that the configuration file `jsdoc_conf.json` should be used.
 - The -r parameter specifies that the blocks should be searched for recursively.
 - The -d parameter specifies the output directory.

3. Open `iris_core/docs/index.html` locally in your browser.
