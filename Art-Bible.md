# Art Style
The base of the project is to get the art from free sources we find online and modify it to make the game look the way we want and in our style. The style we have tried is to  add a watercolor brush-stroke, because that way the art gets a more unique style and with Photoshop can be done really quickly. So, the three programs that we are going to use for this project to work on the art are  Photoshop, previously mentioned, Procreate to draw some unusual things(for example some UI elements) and finally Tiled to build everything

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/Conversi%C3%B3n.png)

The aspect ratio of the screen was a subject to look up, because we were thinking between making it 16:9 or 4:3. The second one was on point because we wanted an old game aesthetic for our project, because 4:3 was used formerly.But, we ended up choosing 16:9 because that way could help us adding UI elements freely without intervene in the field of view(since we need to put a minimap and other options.

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/Aspect%20Ratio.png)

Speaking of the terrain, it will be big enough to let us build whatever we want, and we must be able to explore the map but without getting lost in it. So, we have decided that the map size will be 150x150 patterns of 64x32px.The scale of the objects will be little or very similar to the example of the images above.

As we can see in the image, everything is composed by some inanimated objects that will build the map itself. However, there will also be others like, caves, docks, signs , different kinds of trees and buildings, etc. In the other hand, the alive objects(not shown in the image above) like troops, we can estimate that their size would be ¾ parts of the big door of the big building.

Everything will be build with the program Tiled, this one provides us the power of building different layers with the tiles we have to give the effect of overlapping(ascending order, layer 1 is the lowest one).

1. Terrain Tiles (grass, watter...)
2. Buildings
3. Trees and details
4. Mountains
5. 2n Level (Terrain, buildings...)

The weather of the game will be a neutral day, to not draw the player attention into color changes or unnecessary shadows.

# Character Troops
Due to the characters will not be seen in a big scale or big crowds, their poses, clothes, expressions and proportions won’t be important, also all of them show similar ones. Although, it will be important to focus on their speed when walking or attacking(can be checked [here](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)).

However, there will be the following requirements to make any Spritesheet of the troops:

* Every file that contains a Spritesheet of a character must be presented with the PNG format, because it gives us the possibility of transparency.
* Every character must contain 5 different poses: Idle, Walk, Attack, Get Hit and Death. Every pose will have 8 different directions(up, down, left right and all diagonals).Making the character have 40 different animations.
* Every SpriteSheet should have the basic characteristics to work properly. Every frame of the animation must be put in a grid. Player animations will be implemented in the code through Tiled animations.
* Every character must have the watercolor brush-stroke given in Photoshop and must respect the color palette, tone,  saturation, brightness and proportions with the other characters.

Finally, all characters will be shown with the proportions between them:

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/All%20Characters.png)

As we can see, there are 4 different types of troops, where the first two are the most common ones, so they are part of the most quotidian design and the other two are typical designs of the two mythologies, more espectacular. Every Spritesheet of the troops can be found in this [link](https://github.com/Misioneros-Studio/Mythology-Parade/tree/master/Art/Characters).

# Buildings
On the buildings that will be on the map, the main one will be the "Main City", then there will be three more types of constructions for each side that will be: Monastery, Temple and Military Camp. The following image shows a table where the different constructions are seen:

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/Buildings%20Table.png)

You can see the Buildings Spritesheet [here](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Art/Buildings/Buildings.png). More information in the [design section](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings-basic-stats).

# Level of Detail
About the level of detail, we will focus on add detain in troops and buildings so we can distinguish everything more easily from the elements of the map(mountains, rivers…) because they have more detail, the terrain elements have basic colors and there is no need to draw the user attentions with these tiles.

# Camera
Isometric map, camera will be similar to the one in the example.

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/Camera.png)

More details about assets distribution in the design part.

# Color Palette
We will use non saturated colors, because this is a war game, and non saturated colors are more related to belic games and games not for children.

The main color will be green(grass in the map), brown for buildings and roofs,and blue for the detail on the characters as well as the buildings and the sea.

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Art/Color%20Palette.png)

# Art of UI
For the UI, the art we are using will be taken from the game”Age of Mythology” and “Imperium”, but will be modified to adapt it into our needs and style.

The main menu screen will present the logo of the game(Seen at our principal webpage) and all its functions. HUD will present all the functionalities related to the buildings/characters with its respective art. To the right side  we can see the minimap, that will be the representation of the full map in a smaller scale.To let the player know quickly where he is.

About UI animations, we will try to make the UI elements appear and disappear through transitions with the brush-stroke to make a Fade-Out, to strengthen the style of the game.
Buttons will get darker when the player puts the mouse on top of them and when the player clicks on them.

To know more about UI in this [link](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/UI).

You can get all the UI SpriteSheets [here](https://github.com/Misioneros-Studio/Mythology-Parade/tree/master/Art/UI).

# Technical Guide
Every Spritesheet must be exported in .png, because allows us to use transparency and its compatible with the other parts of the game. One of our limitations is to not waste a lot of memory with the Spritesheet images, so, we will try to reduce their space putting the maximum quantity of information in the minimum space.

Tools that will be used are GIFs transformators online and them finish building the spritesheet in photoshop

Name of the spritesheet must follow this specific nomenclatures, these are: 

* Character Spritesheet:Character name + Spritesheet
* Building/Terrain Spritesheets: Descriptive name and version because due to color changes there might be different versions.

Every Spritesheet from every character  must have 5 moviments and 8 different directions. So every character will have a minimum of 40 animations. Pushbacks technique is not viable so we will use the animation tool for tiles in Tiled.This program allows us to go from a grid and select every frame of every animation and then export them in .tmxm and we will have the tile id and its duration in ms.

# References
Principal mechanic of the game is completely original.However the art, has used some references.

* Sprite of buildings are from [Age of Empires II](https://en.wikipedia.org/wiki/Age_of_Empires_II) from this [page](https://www.spriters-resource.com/pc_computer/ageofempiresii/).
* Sprites of troops from [Baldur’s Gate](https://en.wikipedia.org/wiki/Baldur%27s_Gate) from this [page](https://d2mods.info/resources/infinitum/index-anims-ac.html).
* Sprites of UI from and [Age of Empires II](https://en.wikipedia.org/wiki/Age_of_Empires_II) from this pages ([1](https://www.spriters-resource.com/pc_computer/ageofempiresii/sheet/51448/), [2](https://www.spriters-resource.com/pc_computer/ageofempiresii/sheet/118253/), [3](https://www.spriters-resource.com/pc_computer/ageofempiresii/sheet/51447/) & [4](https://ageofempires.fandom.com/wiki/User_interface?file=Uivikings.png)) and [Imperium](https://en.wikipedia.org/wiki/Imperivm:_Great_Battles_of_Rome) from [this page](https://www.google.com/imgres?imgurl=https://media.moddb.com/images/mods/1/44/43914/menu.png&imgrefurl=https://www.moddb.com/mods/imperivm-gbr-plus&tbnid=psZP2IRCASZteM&vet=1&docid=-fL3DgH5w23NaM&w=1024&h=768&q=imperivm+menu&source=sh/x/im). In future, we'll take references from [Age of Mythology](https://en.wikipedia.org/wiki/Age_of_Mythology)
* Sprites of terrain from these different webpages ([terrain](https://opengameart.org/content/grassland-tileset), [rocks](https://opengameart.org/content/castle-walls-isometric-64-x-128)).

Every sprite will be modified with the watercolor brush-stroke technique to give it our own style of Mythology Parade.