<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [The authPass language object](#the-authpass-language-object)
- [Registering translations](#registering-translations)
- [Setting strings to be translated by the system](#setting-strings-to-be-translated-by-the-system)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

*Please note that this transaltion API is likely to change as Iris' own translation system is being replaced by an existing NPM module that is more flexible*

Iris comes with a translation system that allows text strings to be altered when they are displayed to a user depending on context such as the user's language.

Language doesn't have to mean a national language. It can be anything that changes the format of how text is written out. A site might want to, for example, change the tone of a system message using the translation system.

## The authPass language object

Though any variable can be used to set how a string should be translated, a `language` attribute on the current user's authPass should be used in most cases.

To change this depending on circumstance use `hook_auth_authpass` to set the user's language for a session (page request etc).

```javascript

iris.modules.mymodule.registerHook('hook_auth_authpass', 0, function(thisHook, authPass){

  if(thisHook.context.req.url.indexOf("/cz/") !== -1){

    authpass.language = "cz"    

  } 

  thisHook.pass(authPass);

})
```

## Registering translations

The `iris.registerTranslation` function can be used to set a translation for a string in a given language. It takes the language you are translating to, the string you are translating and the string that it gets translated to. Variables in strings (that don't get changed by translation but can be moved around in order) are prefixed by a %.

For example: 

```javascript
iris.registerTranslation("de", "Hello %first %second", "Ahoj %first %second");
```

If the system is asked to translate the string `Hello %first %second` into Czech (cz), this translation would activate and change the "Hello" to "Hallo" without changing the variables.

## Setting strings to be translated by the system

The `iris.t` function can be used to pass a text string through the translation system. It takes two parameters:

* The translation string itself, with % signs prefixing any variables that are dynamic and should not be translated.
* A keyed object containing the values for any % prefixed variables in the translation string.

For example:

```javascript

iris.t("Hello %first %second", {first: "Filip", second: "Hnízdo"}, "cz")

```