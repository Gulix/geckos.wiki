# Color Picker

**Color Picker** fields are controls limited to the selection of a color. A frame with the RGB Color Palette is opened, and you can select any color in it. The selected color can then be used in the definition of the canvas elements. Note that this control comes from [JSColor](http://jscolor.com/).

    "fields": [
        { "name": "myfieldname", "label":"My field", "default": "226666", "type": "color" } 
    ]

The **default** property here is set to a RGB value, without the starting `#`.

## Using the variable

With each **Color Picker`** field created, a variable is created. To use it in the _canvasFields_, have the value of a property set to the string `$myfieldname`. It will be replaced by the value set in the field. 

Note that this value will not create a color, because of the missing `#` character. But you can set an [[Advanced String Variable|Canvas-Advanced-String-Variables]] in the form of `#$myfieldname$` to set a valid color. The properties **fill**, **backgroundColor**, **stroke** are perfect match for this kind of variable.

## Special Values

**Geckos** uses the [TinyColor](https://github.com/bgrins/TinyColor) library to manipulate the colors. With the _Advanced String Variable_ of a color field, many functions are available.

As stated above, the classic `$myField$` variable will be replaced by the hexadecimal value of the color, without the `#` character. But some [[Canvas-Advanced-String-Variables#special-values|Special values]] are also available. 

### Simple values

### Consecutive values

