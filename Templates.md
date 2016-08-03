# Templates

Template in **Geckos** are the heart of the engine. Without it, no card can be edited. But what is a Template exactly, and how can you make your own ?

## Template's Overview

A template is a JSON object. It's a way of formatting information so that the engine of **Geckos** understand it. To create such a file, simply create a text file, with for example the name _myTemplate.json_. Here's the skeleton of the file :

    {
        "description": { },
        "fonts" : [ ],
        "sharedOptions": [ ],
        "styles" : [ ]
     };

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

## Custom Fonts

The **fonts** element in the template is optional. Any template will work even if it's missing. 

If you need specific font inside your template, that you're not sure the users will have them installed on their computer, then it's a good idea to use this part of the template.

See [[Custom Fonts|Templates-Custom-Fonts]] for an explanation on how to add a font to your template.

## Shared Options

This part is described in the [Dropdown Menu page](Templates-Choice-input#sharing-options).

## Styles

The **Styles** part of a template stores the elements that will generate the image. It includes the size of the card, the editable fields, the card elements, ...

Each template can include numerous styles (for different languages, with different design but same data, ...), and that's why the **Styles** of a template is an array of Styles.

See the [Styles](Styles) section for a more complete description of a Style.