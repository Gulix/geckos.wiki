
> **En cas d'erreur** - En suivant ce tutorial, il se peut que les modifications de votre template ne soient pas mises à jour. Commencez par vérifier l'intégrité de votre code Json avec un outil comme [Json Validator](http://jsonlint.com/). Vous avez peut-être oublié une virgule, une accolade, ... ? Cet outil vous aidera à l'identifier. 

> Il se peut aussi que le logiciel en lui-même ne fonctionne pas correctement. Rappelez-vous qu'il s'agit toujours d'une version alpha. Créez une [nouvelle Issue](https://github.com/Gulix/geckos/issues/new) et décrivez votre problème, avec le nom et la version de votre navigateur, le contenu de votre console Javascript (si vous savez comment l'obtenir), et le code de votre template.

# Tutoriel - Une carte en partant de zéro

Bienvenue dans ce premier tutoriel pour Geckos, qui expliquera, étape par étape, comment créer un template basique. Nous allons créer ensemble une carte de champion pour le jeu Blood Bowl. Ainsi vous pourrez avoir des cartes de vos propres champions, ou des champions existants mais avec les photos de vos figurines.

![Nobbla, Classic Chainsaw Player](http://tof.canardpc.com/view/225f309b-1b09-4a4d-94cb-00305317cc9a.jpg "Nobbla, Classic Chainsaw Player")

## Un Template vierge

Commençons avec un template vierge. Pour cela, créons un simple fichier texte, qui contiendra notre objet Json support du template. Appelons le `monTemplate.json`, et ouvrons-le (avec atom.io, notepad++ ou avec votre éditeur de texte préféré). 

Certains champs sont requis pour un template, ajoutons donc la taille de la carte, la couleur de fond et un champ que nous utiliserons pour définir le nom de nos Champions :

    {
      "fields": [
        { "name": "name", "label": "Nom", "default": "Nobbla " }
      ],
      "canvasFields": [
        
      ],
      "canvasBackground": "#FF0000",
      "canvasWidth": 536,
      "canvasHeight": 750
    }
	
C'est notre point de départ. Intégrons ce template dans Geckos. Pour cela, ouvrons la [page de démo](http://gulix.github.io/geckos), affichons la section **Templates**, et copions le code ci-dessus dans la zone du template. Pour valider les modifications, cliquons sur le bouton _Set_.

Retournons à la section **Cards**, et sélectionnons la carte existante. Elle a été mise à jour, mais son ancien nom est resté. Parce que le template par défaut et celui que nous avons créé partagent un champ au nom identique, _name_, les valeurs sont transmises. Créons une nouvelle carte (bouton _Add_) : Nobbla apparaît dans la liste ! Ce nom est la valeur par défaut pour notre champ _name_.

## Un Fond et un Nom

Pour l'instant, notre carte n'est qu'un rectangle rouge. C'est parce que notre tableau _canvasFields_ est vide. En utilisant FabricJS (et son [kitchensink](http://fabricjs.com/kitchensink)), nous pourrions construire les éléments de la carte : étoiles, cadres, ... Mais ce sera l'objet d'un autre tutorial, pour une autre carte.

Nous nous contenterons ici d'un fichier png pour le fond de la carte. Voici [le fichier image](http://tof.canardpc.com/view/2346e727-216f-4841-bff4-8041db9d94e2.jpg) que nous utiliserons. 

Le fichier étant hébergé sur un serveur web, nous pouvons utiliser son url, et ainsi placer l'image dans le canvas (le canvas est la zone dans laquelle la carte sera dessinée) : 

    "canvasFields": [
      { "type": "image", "width": 536, "height":750, "src": "http://tof.canardpc.com/view/2346e727-216f-4841-bff4-8041db9d94e2.jpg" }
    ],

Cela fonctionne, mais que se passe-t-il si le serveur est inaccessible ? Ou si l'image est retirée du serveur ? Et bien notre template devient inutile. Et ce n'est pas ce que l'on veut. Mais il existe un moyen d'inclure des images dans un template. On appelle cela les [DataUrl](https://en.wikipedia.org/wiki/Data_URI_scheme). Il s'agit de _traduire_ un fichier en une chaîne de caractères, que le navigateur pourra ensuite _détraduire_, récupérant ainsi le fichier original.

Pour obtenir cela, on peut utiliser le [DataUrl Maker](http://dataurl.net/#dataurlmaker), et déplacer notre fichier image dans le cadre prévu pour récupérer ensuite notre DataUrl. La chaîne obtenue remplace l'url de notre fichier. Cela va augmenter la taille de notre template en conséquence, mais notre template n'aura pas de dépendance externe : 

    "canvasFields": [
      { "type": "image", "width": 536, "height":750, "src": "data:image/png;base64,iVBORw0KGgoA5CYII=" }
    ],

Copions cette nouvelle section de code à la place de l'ancienne section _canvasFields_. Puis appuyons sur le bouton **Set**, et admirons notre carte être mise à jour.

Nous avons maintenant le fond de notre carte, mais nous voulons pouvoir éditer notre carte. A notre disposition se trouve déjà un [[champ d'édition|Templates#editable-fields]] pour la variable _name_. Voyons ce que l'on peut en faire. C'est un [[Input Text Field|Templates-Input-Text]] (Champ de texte), qui génère une variable de type _$name_.

Ajoutons un élément de type **textbox** sur la carte, en haut entre les étoiles. Pourquoi ne pas utiliser utiliser un élément **text**, plus simple ? Parce que l'élément textbox nous permet une utilisation plus flexible, assurant l'alignement et les sauts de ligne automatiques. Ajoutons ce code à la section _canvasFields_ du fichier json, séparé de la définition de l'image de fond par une virgule.

    { "type": "textbox", "text": "$name", "left": 91, "top": 11, "width": 351, "textAlign": "center" }

Cela reste assez simple : on ajoute une _textbox_, à la position {91, 11}, avec une largeur de 351 pixels, et un alignement du texte centré. Grâce à la variable **$name**, notre carte affiche correctement le nom de notre champion. Cette variable récupère sa valeur dans le champ de saisie associé. Seulement, l'affichage du texte laisse un peu à désirer. La [documentation de FabricJS](http://fabricjs.com/docs/fabric.Textbox.html) liste de nombreuses propriétés pour les objets de type textbox. Ajoutons-en quelques-unes.

    { "type": "textbox", "text": "$name", "left": 91, "top": 11, "width": 351, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700 }

Nous avons utilisé trois propriétés : 

* **fill** indique la couleur utilisée pour le texte. On utilise une chaîne représentant la couleur en hexadécimal.
* **fontFamily** indique la police utilisée. Geckos va chercher parmi les polices de l'utilisateur, alors utilisons des polices communes (ou utilisons des [[polices personnalisées|Templates-Custom-Fonts]]).
* **fontWeight** définit l'épaisseur du texte. On peut y utiliser des valeurs numériques (400, 600, 800, ...) ou des chaînes de caractères ("bold", "normal", ...). "bold" passe le texte en gras.

Nous n'avons pas utilisé la propriété **fontSize** pour définir la taille de notre texte. Elle existe pourtant, et possède une valeur par défaut de 40 (voir la [documentation de FabricJS](http://fabricjs.com/docs/fabric.Textbox.html#fontSize)), et cette taille convient à nos besoins. Utilisons-la quand même et plaçons la taille à 38. Notre section _canvasFields_ ressemble maintenant à ça (la DataUrl a été réduite pour faciliter la lecture) :

    "canvasFields": [
      { "type": "image", "width": 536, "height":750, "src": ""data:image/png;base64,iVB...." },
      { "type": "textbox", "text": "$name", "left": 91, "top": 11, "width": 351, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 38 }
    ],

Notre carte affiche maintenant le nom de notre Champion ! En le modifiant dans le champ de saisie, cela modifie également l'image (dès la sortie du champ de saisie). Parfait ! Ajoutons d'autres champs !

![Ca devrait ressembler à ça](http://tof.canardpc.com/view/b41d1511-19ee-4722-ad4e-6d6e6875c5f8.jpg)

## Une histoire de sélection

Avant de penser à ajouter d'autres **champs de saisie** à notre template, complétons la carte. Chacun des cadres prévus sur la carte pour accueillir nos valeurs éditables n'a pas de texte de description. Nous allons les insérer en ajoutant des **textbox** au tableau _canvasFields_. Ces éléments ne seront pas reliés à une variable, et on aurait tout aussi bien pu les intégrer à l'image de fond.

Mais imaginons que l'on souhaite proposer cette carte dans plusieurs langues. Nous aurons juste à modifier la valeur de ces champs plutôt que d'éditer l'image de fond et devoir récupérer la nouvelle _dataurl_ correspondante. Alors, ajoutons ces **textbox** !

      { "type": "textbox", "text": "$name", "left": 91, "top": 11, "width": 351, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 38 },
	  { "type": "textbox", "text": "MVT", "left": 386, "top": 126, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	  { "type": "textbox", "text": "FORCE", "left": 386, "top": 218, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	  { "type": "textbox", "text": "AGILITE", "left": 386, "top": 310, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	  { "type": "textbox", "text": "ARMURE", "left": 386, "top": 402, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	  { "type": "textbox", "text": "EQUIPES", "left": 386, "top": 494, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	  { "type": "textbox", "text": "COMPETENCES", "left": 18, "top": 494, "width": 347, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 }
	],

I've repeated the **$name** field to show you what part of the template I've modified. Don't repeat it. To know where to put those new fields, open up your background image in an image editor, like [Paint.NET](http://www.getpaint.net/index.html), and select the area where you want to put your field. The coordinates of your selection are usually shown on the bottom info bar.

No height is set for the TextBoxes, as they auto-adjust their height, depending on how much text they got.

Now, let's think of our 4 fields for the player's attributes : Movement, Strength, Agility & Armour. We could use a **text input** field, but the user could then put an Agility value of "XX", which is meaningless. We'll opt instead for a [[dropdown menu|Templates-Choice-input]], with only the existing and accepted values proposed.

First, we'll go back to the _fields_ section of the template. We'll add four **options fields**. For each, we define the options that the user will be able to select. Each option has a value and a text. The text is (for now) only used as a way to display the options.

    "fields": [
      { "name": "name", "label": "Name", "default": "Nobbla" },
	  { "type": "options", "name": "movement", "label": "Movement", "default": "6", 
	    "options": [ 
		  { "option" : "1", "text": "1" },
		  { "option" : "2", "text": "2" },
		  { "option" : "3", "text": "3" },
		  { "option" : "4", "text": "4" },
		  { "option" : "5", "text": "5" },
		  { "option" : "6", "text": "6" },
		  { "option" : "7", "text": "7" },
		  { "option" : "8", "text": "8" },
		  { "option" : "9", "text": "9" },
		  { "option" : "10", "text": "10" }
	    ]
	  },
	  { "type": "options", "name": "strength", "label": "Strength", "default": "3", 
	    "options": [ 
	      { "option" : "1", "text": "1" },
		  { "option" : "2", "text": "2" },
		  { "option" : "3", "text": "3" },
		  { "option" : "4", "text": "4" },
		  { "option" : "5", "text": "5" },
		  { "option" : "6", "text": "6" },
		  { "option" : "7", "text": "7" }
	    ]
	  },
	  { "type": "options", "name": "agility", "label": "Agility", "default": "3", 
	    "options": [ 
		  { "option" : "1", "text": "1" },
		  { "option" : "2", "text": "2" },
		  { "option" : "3", "text": "3" },
		  { "option" : "4", "text": "4" },
		  { "option" : "5", "text": "5" }
	    ]
	  },
	  { "type": "options", "name": "armour", "label": "Armour", "default": "8", 
	    "options": [ 
		  { "option" : "5", "text": "5" },
		  { "option" : "6", "text": "6" },
		  { "option" : "7", "text": "7" },
		  { "option" : "8", "text": "8" },
		  { "option" : "9", "text": "9" },
		  { "option" : "10", "text": "10" }
	    ]
      }
    ],

Edit your template code, and click the **Set** button. Under the previous **Name** field, 4 new fields appears : that's our **options** fields !

![Our new fields](http://tof.canardpc.com/view/e4029eb8-4ecc-4aaf-b053-881f35abc011.jpg)

Now, like we did previously, we'll add four new **Textboxes** in our _canvasFields_ section. Those elements will have a **text** property set with the variables that are generated by our options. Right now, the only variable generated by an option field is the text of the _value_ property.

So, we add four new fields for our canvas, linked to our four new variables. We use again **textboxes**, with an adjustment of the color and the size. Here is the added code, the first line being one already existing for you to know where to paste this code :

    { "type": "textbox", "text": "SKILLS", "left": 18, "top": 494, "width": 347, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
	{ "type": "textbox", "text": "$movement", "left": 389, "top": 160, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
	{ "type": "textbox", "text": "$strength", "left": 389, "top": 252, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
	{ "type": "textbox", "text": "$agility", "left": 389, "top": 344, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
	{ "type": "textbox", "text": "$armour", "left": 389, "top": 436, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 }

We've now got an editable card, but some fields are still missing. Let's illustrate our card !

## Mug Shot

Our Star Player need a photo to be correctly identified. For this purpose, we'll use an [[Image field|Templates-Image-Input]]. This type of field allows the user to load an image for each card. 

Right now, the Image input is pretty basic. But it's [planned to evolve](https://github.com/Gulix/geckos/issues/37). For the moment, the user has to ensure his image file corresponds, in ratio, to the image frame on the card.

To add the **Image input** field, just add this line to the _fields_ part of the template :

    { "type": "image", "name": "portray", "label": "Portray" }

This field will generate a **$portray** variable, which will contain the image field in the form of a dataurl (remember ?). Just what we need to add a field image to our canvas :

    { "type": "image", "left": 15, "top": 124, "width": 354, "height":352, "src": "$portray" }

**Set** the template to update your modifications, and a new field appears.

![Select your image file](http://tof.canardpc.com/view/56b51016-9fa4-4e65-bf31-80739de3dc64.jpg)

Load your image and see it on the card :

![Nobbla in person !](http://tof.canardpc.com/view/d96f2df9-965f-442f-a7bd-829a6cbd7677.jpg)

## Skills to complete the card

Three fields are still missing. Let's start with the easier one.

Each Star Player requires a certain amount of Gold Pieces to be recruited. Let's add an input field that will appear in the bottom of the card. The editable field :

    { "name": "cost", "label": "Cost", "default": "80.000 GP" }

And the canvas field :

    { "type": "textbox", "text": "$cost", "left": 18, "top": 684, "width": 504, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 40, "fontStyle": "italic" }

The new thing here is the use of the **fontStyle** property in the canvas field. It sets the text to italic.

The next input field will be a new one : the  [[Multiline Text Input|Templates-Multiline-text-input]] field. It works like the classic **Text input** field, but allows the user to add line-breaks. We'll add two fields :

    { "name": "skills", "label": "Skills", "default": "", "type": "multiline" },
    { "name": "teams", "label": "Teams", "default": "All", "type": "multiline" }

We now add two more **textboxes** that will be linked to these two fields :

    { "type": "textbox", "text": "$skills", "left": 20, "top": 524, "width": 342, "textAlign": "left", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 500, "fontSize": 28 },
    { "type": "textbox", "text": "$teams", "left": 388, "top": 524, "width": 128, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 600, "fontSize": 22 }

Those fields use an automatic wrapping method : lines that are too long are broken to be displayed on several lines.

## That's it ?

For this tutorial, yes, that's it. You know have a functional template that allows you to get Star Player cards. Of course, with the help of this tutorial, I encourage you to create your own template for your own needs. I will soon open a place to share the templates, and the demo page will host various templates (when [this issue](https://github.com/Gulix/geckos/issues/30) is completed).

If you have any trouble with this tutorial or the software, feel free to ask me for help, via the creation of an [Issue](https://github.com/Gulix/geckos/issues/new), or via a message on a forum in which I'll participate.

## Full code of the template

    {
      "fields": [
        { "name": "name", "label": "Name", "default": "Nobbla" },
        { "type": "options", "name": "movement", "label": "Movement", "default": "6", 
          "options": [ 
            { "option" : "1", "text": "1" },
            { "option" : "2", "text": "2" },
            { "option" : "3", "text": "3" },
            { "option" : "4", "text": "4" },
            { "option" : "5", "text": "5" },
            { "option" : "6", "text": "6" },
            { "option" : "7", "text": "7" },
            { "option" : "8", "text": "8" },
            { "option" : "9", "text": "9" },
            { "option" : "10", "text": "10" }
          ]
        },
        { "type": "options", "name": "strength", "label": "Strength", "default": "3", 
          "options": [ 
            { "option" : "1", "text": "1" },
            { "option" : "2", "text": "2" },
            { "option" : "3", "text": "3" },
            { "option" : "4", "text": "4" },
            { "option" : "5", "text": "5" },
            { "option" : "6", "text": "6" },
            { "option" : "7", "text": "7" }
          ]
        },
        { "type": "options", "name": "agility", "label": "Agility", "default": "3", 
          "options": [ 
            { "option" : "1", "text": "1" },
            { "option" : "2", "text": "2" },
            { "option" : "3", "text": "3" },
            { "option" : "4", "text": "4" },
            { "option" : "5", "text": "5" }
          ]
        },
        { "type": "options", "name": "armour", "label": "Armour", "default": "8", 
          "options": [ 
            { "option" : "5", "text": "5" },
            { "option" : "6", "text": "6" },
            { "option" : "7", "text": "7" },
            { "option" : "8", "text": "8" },
            { "option" : "9", "text": "9" },
            { "option" : "10", "text": "10" }
          ]
        },
        { "type": "image", "name": "portray", "label": "Portray" },
        { "name": "cost", "label": "Cost", "default": "80.000 GP" },
        { "name": "skills", "label": "Skills", "default": "", "type": "multiline" },
        { "name": "teams", "label": "Teams", "default": "All", "type": "multiline" }
      ],
      "canvasFields": [
        { "type": "image", "width": 536, "height":750, "src": "data:image/png;base64,iVBORw0KGgoAASUVORK5CYII=" },
        { "type": "textbox", "text": "$name", "left": 91, "top": 11, "width": 351, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 38 },
        { "type": "textbox", "text": "MOVEMENT", "left": 386, "top": 126, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "STRENGTH", "left": 386, "top": 218, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "AGILITY", "left": 386, "top": 310, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "ARMOUR", "left": 386, "top": 402, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "TEAMS", "left": 386, "top": 494, "width": 132, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "SKILLS", "left": 18, "top": 494, "width": 347, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 22 },
        { "type": "textbox", "text": "$movement", "left": 389, "top": 160, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
        { "type": "textbox", "text": "$strength", "left": 389, "top": 252, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
        { "type": "textbox", "text": "$agility", "left": 389, "top": 344, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
        { "type": "textbox", "text": "$armour", "left": 389, "top": 436, "width": 124, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 36 },
        { "type": "image", "left": 15, "top": 124, "width": 354, "height":352, "src": "$portray" }, 
        { "type": "textbox", "text": "$cost", "left": 18, "top": 684, "width": 504, "textAlign": "center", "fill": "#FFD800", "fontFamily": "Arial", "fontWeight": 700, "fontSize": 40, "fontStyle": "italic" },
        { "type": "textbox", "text": "$skills", "left": 20, "top": 524, "width": 342, "textAlign": "left", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 500, "fontSize": 28 },
        { "type": "textbox", "text": "$teams", "left": 388, "top": 524, "width": 128, "textAlign": "center", "fill": "#000000", "fontFamily": "Arial", "fontWeight": 600, "fontSize": 22 }
      ],
      "canvasBackground": "#FF0000",
      "canvasWidth": 536,
      "canvasHeight": 750
    }