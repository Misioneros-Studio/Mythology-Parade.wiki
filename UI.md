1. [Flow Diagram](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/UI#flow-diagram)
2. [Layouts explained](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/UI#layouts-explained)
3. [Art point of view of UI](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/UI#art-point-of-view-of-ui)
4. [Sprites](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/UI#sprites)

## Flow Diagram
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/WorkflowUI.png)

In this image we have the flow diagram of the game, that shows all the UI layouts of the different screens appearing in the game (most of them menus). As shown in the image, when the player starts the game, it is shown a menu with different menus that prompt messages or take to a new screen. After starting a new game, the player is shown with the HUD (explained later in the next section with other screen's layouts) and if the key "Esc" is pressed, a menu will be shown with a lot of buttons (mostly all of them, after being pressed, show a confirmation message). When the player wins or loses the game (or surrenders) a message will appear indicating that the game is over and whether the player has won or lost the game, then the player will be taken to the first menu, where the cycle will be repeated. 

## Layouts explained
Now, the layouts of some screens will be explained in order to be easier to understand (however, all the menus won't appear because are self-explanatory):
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/in%20game.png)

This image shows the HUD's layout that will appear while the player is playing the game. The HUD will appear in the bottom of the screen in order to avoid distracting and difficulting the vision of the player. This HUD is divided in three sections (which two of these are divided also in three sections) and each one helps the player have a better understanding of the situation of the game and facilitates him to play. The first section is the minimap, located at the far right of the HUD, where the player will be able to see at all times the player's units and buildings in a representation of the map. The second section is the currency statuses, located at the far left of the HUD, where the player will be able to always check in a fast way the number of currency that has in that moment. This section is divided in three subsections, the first one (located where the letters PF appear) is where the [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith) is shown, the second one (located where the letters PC appear) is where the [sacrifices](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#sacrifices) is shown, and the third one (located where the letters PS appear) is where the [prayers](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#prayers) is shown. The third section is located at the middle of the HUD (between the minimap and the currency statuses) and depends of the unit/building that the player is selecting, like the second section, this section is divided in three subsections. The first one is the one located at the middle and here will appear information about the unit or building that the player is selecting (if the player is not selecting anything, this subsection will appear blank), the information that will appear will be the name and a portrait of what is selected and some stats that will vary depending of what is being selected (example of stats are health, range, influence...). The second one is the one located below the words "Units Selected" and here will appear all the units that the player has selected and are ready to obey the player's orders (if the player has not selected anything, this subsection will appear also blank), this will help the player know which units will effectuate and order (like move or attack) when the player commands it. The third one is the one located below the words "Available Actions" and here will appear all the possible actions that the player can effectuate by clicking on it, these actions will vary depending of the unit or building selected (for example if a Pikeman is selected the action _attack_ will appear, on the other hand, if a monastery is selected, then this action will disappear and the action _generate monk_ will appear), one exception of this is the action _investigate_ which will appear always.

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/credits.png)

This image shows the credits' layout where the player can see who has done the game. This window is divided in eight columns (each one for a member of the team), four in the upper section of the window and four in the bottom part. In each column there is the name of the member, a picture of him, the role/s that has been tasked (such as leader or lead designer) and a link (probably in the form of github's logo) that will redirect to the member's github. Finally, there is a button that will close the window (the one with the word "close").

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/in%20game%20tree.png)

This image shows the tech tree's layout where the player can see the different options to research. Here, the player will be able to click the unit, building or miracle/disaster in order to research it for use it later in the game. Also, there is a button that will close the window (the one with the word "close").


![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/tutorial.png)

This image shows the tutorial' layout where the player can see how to play the game. Even though the tutorial is not defined at all, it is most probable that will consist of a text explaining how to play the game with some images that will help understanding the text. Finally, there is a button that will close the window (the one with the word "close").
## Art point of view of UI
Even though there are some sprites ready to be used in the making of the game (see the next section), because most elements of the UI are static and of a small dimensions, this team has decided to create some of the elements of the UI of this game. However, in order to do it, the team needs some visual referents to help them maintain the same art style throughout the game. Because the game is about greek and nordic mythology, the style is decided to be of old European civilizations (like the Greeks, Vikings or Romans). After searching for RTS with this style, the team has found three that will be used as reference when creating the UI elements (also, there are some sprites prepared to use from two of these three games), these games will be listed hereunder:
* [Age of Empires II](https://en.wikipedia.org/wiki/Age_of_Empires_II):

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/age%20of%20empires%20II%20menus.jpg)

Menus of the game Age of Empires II

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/age%20of%20empires%20II%20HUD.jpg)

HUD of the game Age of Empires II

* [Imperivm III](https://en.wikipedia.org/wiki/Imperivm:_Great_Battles_of_Rome):

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/Imperivm%20III%20menu.png)

Menus of the game Imperivm III
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/Imperivm%20III%20HUD.png)

HUD of the game Imperivm III

* [Age of Mythology](https://en.wikipedia.org/wiki/Age_of_Mythology):

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/age%20of%20mythology%20menu.jpg)

Menus of the game Age of Mythology
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/UI/age%20of%20mythology%20HUD.jpg)

HUD of the game Age of Mythology

## Sprites
[Here](https://github.com/Misioneros-Studio/Mythology-Parade/tree/master/Art/UI) is a list of all the sprites of the UI that are ready to be used in the process of this game (the sprites are from the games [Age of Empires II](https://en.wikipedia.org/wiki/Age_of_Empires_II) and [Imperivm III](https://en.wikipedia.org/wiki/Imperivm:_Great_Battles_of_Rome)).