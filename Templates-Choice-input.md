# Dropdown List fields

**Dropdown List** fields are useful when an information on the card is a choice to be selected from a list of options. A _Dropdown List_ is created, with the options set in the template. A default choice is selected, and the user can change it to modify the value on the card.

    "fields": [
        {
            "name": "withoptions", "label": "Choose one", "type": "options", "default": "option1",
            "options" : [
                { "option" : "option1", "text": "Option 1" },
                { "option" : "option2", "text": "Option 2" },
                { "option" : "option3", "text": "Option 3" }
            ]
        }
    ]

To set a field to the **Dropdown List** type, set the `type` property to `options`. You can the add a new property, name `options`, which is an array. Your options are there.

`option` is the name of the option, which is used to set the `default` value, or to be retrieved through a variable inside the canvas. `text` is the text displayed inside the **Dropdown List**. 

## Using the variable

With each **Text input** field created, a variable is created. To use it in the _canvasFields_, have the value of a property set to the string `$myfieldname`. It will be replaced by the value set in the field.