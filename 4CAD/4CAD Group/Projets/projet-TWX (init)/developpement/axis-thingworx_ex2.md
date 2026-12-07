
Projet ThingWorx


### Projet : 
- Lupus Whispers v0

### Things : 
- Map1
- Map2
- Map3
- Player 1

### Thing Template :
- MapTemplate
	- Properties
		- backgroundImage (image)
		- enemyPosition (localisation)
		- isUnlocked (boolean)
		- mapName (string)
		- mapSize (number)
		- nextMapName (string)
		- playerPosition (localisation)
	- Services
		- CheckCollision (localisation enemyPosition => boolean)
		- UnlockMap (str playerName => str)

- PlayerTemplate
	- Properties
		- isAlive (boolean)
		- mapLevel (string)
		- playerAlias (string)
		- position (localisation)
		- score (number)
	- Services
		- MovePlayer (str direction => boolean)

### Mashup :

| Mashup                | Type                   | Description                                      |
| --------------------- | ---------------------- | ------------------------------------------------ |
| Menu Principal        | Navigation             | Point d’entrée du jeu.                           |
| Sélection de la Carte | Sélection              | Choix des cartes débloquées.                     |
| Jeu (par carte)       | Jeu dynamique          | Affichage et interaction avec la carte en cours. |
| Game Over             | Fin de partie          | Affichage du score et options de redirection.    |
| Classement            | Scores                 | Affichage des meilleurs scores.                  |
| Paramètres            | Configuration          | Personnalisation du joueur.                      |
| Aide                  | Documentation          | Explication des règles.                          |
| Victoire              | Fin de partie (succès) | Félicitations et score total.                    |


Idée 1 :
	Je suis dans mon mashup homepage, j'ai fais un texte area et un button submit, comment je fais pour que ce button cré un nouvel enregistrement (créer un new thing appelé Player2 basé sur le template PlayerTemplate donc toutes les zones déjà près-remplies la seule modification sera

Idée 2 :
	Je suis dans mon mashup homepage



Il n'y a pas de background Image, il y a :
- ...
- Description
- BGImageRepeat
- BGImageSize
- CloselfPopup
- ConfigurationMashuo
- ...


L'image s'affiche maintenant, comment je fais pour que l'image soit mise en fond d'écran, je peux modifier la taille mais uniquement avec des valeurs numérique, pas de pourcentage, actuellement mon image fais 640px, et se trouve en z-index:10, puisque l'image est déjà visible sur mon mashup, maintenant ce qu'il faut c'est mettre 'image dans l'arrière plan pour que les widgets suivants soient posés par dessus sans diffucltés, j'ai un label titre, je veux qu'il soit visbile au dessus de mon image



Maintenant l'objectif c'est que lorsque j'appui sur un bouton 

Je veux créer donc un menu dans le coin droit inférieur, au dessus de mon image avec 4 boutons haut/droite/gauche et droite et formation losange (3 niveaux : 1/2/1) qu'est-ce que je crée comme widget ? dans quel ordre ? et il va falloir que tu m'aides à les positionner



Est-ce que tu aurais une idée de nouveau projet Thingworx, qui soit plus simple et qui reflète une utilité métier, avec un design simple et ergonomique, une palette de couleur simple et agréable, stimulant en me faisant importer des widgets existants


je suis entrain de travailler sur les mashup, je suis entrain de travailler sur le Custom CSS, en précisant la CustomClass de mon composant je mets la propriété position : Absolute, mais thingworx ne semble pas respecter cette demande, l'appel fonctionne bien puisque les autres caractéristiques sont bien appliquées, l'objectif c'est de faire en sorte de que deux composants se chevauchent

j'essaie de placer mes widgets de part et d'autre,

Comment fonctionne widget


Dans le reminders il y a les messages suivant :
GetPropertyValues: does not have an event trigger defined for servic
GetImplementingThingsWithData: does not have an event trigger defined for service


[Image FORET](https://png.pngtree.com/thumb_back/fh260/background/20230611/pngtree-beautiful-cartoon-forest-scene-animated-wallpaper-hd-image_2933141.jpg)
[Image VILLAGE](https://img.freepik.com/free-photo/village-background-asset-game-2d-futuristic-generative-ai_191095-2025.jpg)
[Image MONTAGNE](https://e-tribart.fr/wp-content/uploads/2024/07/cairn-jpg.webp)