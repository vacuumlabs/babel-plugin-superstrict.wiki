
## Using superstrict directive

get inspired by how this works in:

https://github.com/vacuumlabs/babel-plugin-extensible-destructuring

It's possible to use multiple directives together:

    use something, superstrict, something;

It's possible to override optin, optout such as:

    use (something,) superstrict; // transform the file even (in optin mode)
    use (something,) !superstrict; // don't transform the file (in optout mode)

## safeGetAttr and safeGetItem

safeGetAttr (and safeGetItem, I'll just mention safeGetAttr in this paragraph for brevity) should be globally defined functions with syntax:

    safeGetAttr(obj, attr)

implementation of this function should be:
- check if attr is in obj
- if not, check if obj has `@@safeGetAttr` implemented and use it if so
- if not, check if obj has `@@get` implemented and use it if so
- Houston, we have a problem (more on that later)

## Include vs inline mode

in include mode, add 

    var safeGetAttr = require('babel-plugin-superstrict').safeGetAttr
 
to the beginning of each file. In the inline mode, put the function to the beginning of each file.

## Error handling

When property is not found, don't throw an error. Reason: It slows adoption of the plugin. It's better to warn user using `console.error` which will produce scary red message, but won't crash the app. When in tests, mock `console`, such that you can test that `console.error` really gets called with appropriate messages.

