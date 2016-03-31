
## Using safeget directive

get inspired by how this works in:

https://github.com/vacuumlabs/babel-plugin-extensible-destructuring

It's possible to use multiple directives together:

    use something, superstrict, something;

It's possible to override optin, optout such as:

    use (something,) superstrict; // transform the file even (in optin mode)
    use (something,) !superstrict; // don't transform the file (in optout mode)

## safegetattr and safegetitem

safeGetAttr (and safeGetItem, I'll just mention safeGetAttr in this paragraph for brevity) should be globally defined functions with syntax:

    safeGetAttr(obj, attr)

implementation of this function should be:
- 


## Include vs inline mode

in include mode, add 

    var safeGetAttr = require('babel-plugin-superstrict').safeGetAttr
 
to the beginning of each file. In the inline mode, put the function to the beginning of each file.



