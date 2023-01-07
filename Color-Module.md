# Color Module
As with all other modules, you can access the color module with a simple `import raylib_misc;`, but if you only want the color module, it's `import raylib_misc.colors;`. The Color Module is comprised of 3 sub-modules:
* Web colors (`raylib_misc.colors.web`)
* X11 colors (`raylib_misc.colors.x11`)
* Translucent colors (`raylib_misc.colors.translucent`)
All of these modules are just collections of shortcut enums for a raylib Color struct with predefined values using well-known color names that are already familiar to most developers.

## Web Colors
The color names found in the Web color sub-module match exactly one for one the names of the W3C specification. However, the names match the D style conventions of enum names being in camelCase. The colors covered are all basic and extended colors.

## X11 Colors
The color names found in the X11 color sub-module are taken from the X11 color list, obviously, which has been decades in the making and the names in there don't always make sense. The official list has no consistent naming convention and allows for duplicates with alternate spellings to cover the grey vs gray thing. This is not the case here. There is only one instance of each color and its name follows American spelling if there was a duplicate. The names match the D style conventions of enum names being in camelCase. Also, all colors from this module are prefixed with 'x11'; so to use the color green, you'd type `x11Green` for example.

## Translucent Colors
These are compile time functions which use the template syntax to return a raylib Color struct with the specified alpha value. For example green with an alpha value of 100% would be `greenAlpha!255` (results in rgb values 0,255,0,255) while a blue with an alpha value of 65% would be `blueAlpha!165` (results in rgb values 0,0,255,165). The colors offered in this sub-module are, in no particular order, white, black, red, orange, yellow, green, blue, cyan, magenta, brown and purple.