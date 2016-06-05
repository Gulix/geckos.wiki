# Image fields

**Image** fields allow the user to import an image from his computer to the card. An _Open file_ window is opened, and the user can select his image file. The image is then stored inside the page to be displayed on the card.

    "fields": [
        { "name": "portray", "label": "Portray", "type": "image"},
    ]

To set a field to the **Image** type, set the `type` property to `image`. No default value is required.

## Using the variable

An image field stores the image as a [Data-Url](https://en.wikipedia.org/wiki/Data_URI_scheme). Inside the canvas, when a property requires an url to an image, you can then instead set it to the variable `$portray`.