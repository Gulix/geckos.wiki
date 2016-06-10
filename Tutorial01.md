> This tutorial is a work in progress

# Tutorial - A simple template from scratch

Welcome to this first tutorial for Geckos, which will explain, step by step, how to create a simple template. The card that we'll create through this process is a card for the Blood Bowl Starplayers. You can then have your own Star Players cards, or have the classic ones with your minis photos on it.

![Nobbla, Classic Chainsaw Player](http://tof.canardpc.com/view/225f309b-1b09-4a4d-94cb-00305317cc9a.jpg "Nobbla, Classic Chainsaw Player")

## A Blank Template

Let's start with a "blank" template. Some fields are required, so we define the card's size, the background, and one field that we'll use to set the name of our Star Players :

    {
      "fields": [
        { "name": "name", "label": "Name", "default": "Nobbla " }
      ],
      "canvasFields": [
        
      ],
      "canvasBackground": "#FF0000",
      "canvasWidth": 536,
      "canvasHeight": 750
    }
	
So, this is our starting point. Let's put that template in the Geckos. Open up the [demo page](http://gulix.github.io/geckos), display the **Templates** pane, and paste the above code in the template area. Click the _Set_ button to validate the changes.

Go back to the **Cards** pane, and select the existing card. It's linked to the previous template, so _Remove_ it. And finally, _Create_ a new one. Nobbla is there in the list !