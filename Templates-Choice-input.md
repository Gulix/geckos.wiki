# Dropdown List fields

**Dropdown List** fields are useful when an information on the card is a choice to be selected from a list of options. A _Dropdown List_ is created, with the options set in the template. A default choice is selected, and the user can change it to modify the value on the card.

    "fields": [
        { "name": "portray", "label": "Portray", "type": "image"},
    ]

To set a field to the **Image** type, set the `type` property to `image`. No default value is required.

## Using the variable

An image field stores the image as a [Data-Url](https://en.wikipedia.org/wiki/Data_URI_scheme). Inside the canvas, when a property requires an url to an image, you can then instead set it to the variable `$portray`.
