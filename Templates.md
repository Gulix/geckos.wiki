# Templates

Template in **Geckos** are the heart of the engine. Without it, no card can be edited. But what is a Template exactly, and how can you make your own ?

## Template's Overview

A template is a JSON object. It's a way of formatting information so that the engine of **Geckos** understand it. To create such a file, simply create a text file, with for example the name _myTemplate.json_. Here's the skeleton of the file :

    {
        "fields": [ ],
        "canvasFields": [ ], 
        "fonts" : [ ],
        "sharedOptions": [ ],
        "canvasBackground": "#FFFFFF",
        "canvasWidth": 300,
        "canvasHeight": 495,
        "description": { }
     };

## General Informations

The general informations are data that is outside of the two other sections. You can set the general layout of the card you'll be generating. Those fields are required.

    "canvasBackground": "#CCCCCC",
    "canvasWidth": 700,
    "canvasHeight": 495

* **canvasBackground** : defines the background color of the card. Use an hexadecimal color.
* **canvasWidth** : in pixels, the width of the card
* **canvasHeight** : in pixels, the height of the card 

## Description

Description of the template is stored in a `description` object. Currently, four items can be set : 

    "description": 
      { 
        "description": "Basic template for Pulp Alley", 
        "title":"Pulp Alley", 
        "credits": "by Nicolas Ronvel", 
        "url": "https://github.com/Gulix/geckos/"
      },

These informations are displayed in the Template part of the UI, when a Template has been loaded.

## Shared Options

This part is described in the [Dropdown Menu page](Templates-Choice-input#sharing-options).

## Custom Fonts

The **fonts** element in the template is optional. Any template will work even if it's missing. 

If you need specific font inside your template, that you're not sure the users will have them installed on their computer, then it's a good idea to use this part of the template.

See [[Custom Fonts|Templates-Custom-Fonts]] for an explanation on how to add a font to your template.

## Editable Fields

The editable fields will appear on the left side of the UI. Those are the files the user will be filling to update the card's data. You can add as many fields as you want in your template. The order in which they are defined in the file will be the one they are displayed. Several types of fields exist, but each have common values :

    "fields": [
        { "name": "name", "label": "Name :", "default": "Default name", "isNameField": false }
    ]

This describes a simple text input field. The properties shown are common for all the types of fields.

* **name** : the unique name of the field, to identify it and use its value inside the card (better with no space or special characters)
* **label** : text that will be used next to the editable field to describe it
* **default** : default value that will fill the field when a new card is created
* **isNameField** : is this field the one that describe the card ? If _true_, the value of this field will be used to identify the card in the list. See the [[List of cards|List of cards]].

Each type of fields then have different properties that define how it is displayed, what data can be obtained with it, and so on. Here's the list of available editable fields :

* [[Text input|Templates/Text input]]
* [[Dropdown List|Templates/Choice input]]
* [[Checkbox|Templates/Checkbox]]
* [[Image|Templates/Image input]]
* [[Multiline|Templates/Multiline text input]]
* [[Rich Text Field|Templates/Rich Text Field]]
* [[Numeric Input Field|Templates/Numeric Input Field]]
* [[Color Picker|Templates/Color Picker]]

## The Card / Canvas

The canvas fields are processed through the [FabricsJS](http://fabricjs.com/) engine to be then displayed as a card. You can play with this engine in the [Kitchensink](http://fabricjs.com/kitchensink), and get the associated JSON. Then, copy the _objects_ values into the _canvasFields_ of your template : you get your card !

Each _editable field_ of the card generates a variable, that can be used inside the canvas data. Here's the different types of variables (see each type of field to know the variables associated) :

* [[Text variables|Canvas Text Variables]]
* [[Boolean variables|Canvas Boolean Variables]]
* [[Data-Url variables|Canvas Dataurl Variables]]
* [[Advanced variables|Canvas Advanced String Variables]]
* [[JS code variables|Canvas Code Variables]]