# Color Picker

**Color Picker** fields are controls limited to the selection of a color. The selected color can then be used in the definition of the canvas elements.

Two versions of this field exist.

The first one is a frame with the RGB Color Palette, in which you can click to select any color. This control comes from [JSColor](http://jscolor.com/). This method is a good one when you want the final user to be able to select any color he wants. To create such a field, here's the code needed :

    "fields": [
        { "name": "myfieldname", "label":"My field", "default": "#226666", "type": "color" }
    ]

The second one is a **dropdown menu** with a choice of colors. Those colors are defined inside the template, and the user can only select on of those. The control comes from [JQuery.SimpleColorPicker](https://github.com/tkrotoff/jquery-simplecolorpicker). This method is to used when you want to limit the colors to a defined palette (for example, the colours of the faction of your game's universe). To create such a field, here's the code needed :

    "fields": [
        { "name": "myfieldname", "label":"My field", "default": "#226666", "type": "color",
          "options": [
            { "text": "Color 1", "colorValue": "#98F614" },
            { "text": "Color 2", "colorValue": "#226666" },
            { "text": "Color 3", "colorValue": "#9944DD" }
          ]
        }
    ]

In both methodes, the **default** property is set to a RGB value, with the starting `#`. If a list of _options_ is defined, this default value needs to be from the list (if not, or if no default is set, the first one will be used as default).

Any amount of colors can be put in the list of options.

## Using the variable

With each **Color Picker`** field created, a variable is created. To use it in the _canvasFields_, have the value of a property set to the string `$myfieldname`. It will be replaced by the value set in the field.

Note that this value will not create a color, because of the missing `#` character. But you can set an [[Advanced String Variable|Canvas-Advanced-String-Variables]] in the form of `#$myfieldname$` to set a valid color. The properties **fill**, **backgroundColor**, **stroke** are perfect match for this kind of variable.

## Special Values

**Geckos** uses the [TinyColor](https://github.com/bgrins/TinyColor) library to manipulate the colors. With the _Advanced String Variable_ of a color field, many functions are available.

As stated above, the classic `$myField$` variable will be replaced by the hexadecimal value of the color, without the `#` character. But some [Special Values](Canvas-Advanced-String-Variables#special-values) are also available.

### Simple values

`$myField.text$` returns the hexadecimal value of the color : "FF0000" for red for example.

`$myField.hexa$` returns the hexadecimal code of the color : "#FF0000" for red for example.

### Consecutive values
