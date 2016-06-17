# Custom Fonts

Custom fonts are an optional field of the template. It's added at the root of the template, at the same levels than **canvasFields** or **fields** : 

    {
        "fields": [ ],
        "canvasFields": [ ], 
        "fonts" : [ ],
        "canvasBackground": "#FFFFFF",
        "canvasWidth": 300,
        "canvasHeight": 495
    };

In the **fonts** array, you can add as many custom fonts as you need. But what is a custom font ?

## What is a Custom Font ?

A custom font is a font you want to ensure will be accessible by anyone. A custom font is two things : a **fontFamily** that indicates the string we'll use to say "We use that font", and an url to the font file.

    {
        "fields": [ ],
        "canvasFields": [ ], 
        "fonts" : [ 
            { "fontFamily": "MyFontFamily", "src": "url" }
        ],
        "canvasBackground": "#FFFFFF",
        "canvasWidth": 300,
        "canvasHeight": 495
    };

We'll use this font as a [CSS font-face](http://www.w3schools.com/cssref/css3_pr_font-face_rule.asp). 

## The font file and Url

If you host **geckos**, you can add your needed font on you server, and set a relative path to it as the url :

    { "fontFamily": "MyFontFamily", "src": "fonts/myFont.woff" }

You can also sets the url to a distant server, but it might sometimes create bugs (server down, firewall preventing access to the server, server path changed, ...).

    { "fontFamily": "MyFontFamily", "src": "http://www.fonts.com/myFont.woff" }

Finally, as for the images of the canvas, we can use the [[DataUrl|Canvas-Dataurl-Variables]] of a font file. You can find some explanations of this on [SoSweetCreative](http://sosweetcreative.com/2613/font-face-and-base64-data-uri), but the goal is the same as for the images : the font file is translated in a string format, embedded into the template code, and is sure to be present for the user.

    { "fontFamily": "MyFontFamily", "src": "data:application/octet-stream;base64,T1RUTw......" }

See for example the [Warhammer Quest - Silver tower](https://github.com/Gulix/geckos/blob/master/templates/wquest-silvertower-herocard.json) template, that uses such a font.

## The FontFamily

The **fontFamily** property is a String that represents the name of the font. It's better with no spaces or funky characters. This name could follow the original one of the font, but it's not mandatory.

It's now the name that your template will use in order to display text with that font. Any **Text**, **Textbox** or similar fields you will use in the Canvas can use that font :

     { "type": "textbox", "left": 0, "top": 0, "width": 100, "text": "$name", "fontFamily": "MyFontFamily" },

That's how you use **Custom fonts** in **Geckos** !