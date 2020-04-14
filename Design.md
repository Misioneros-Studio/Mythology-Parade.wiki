In this section we are going to expose all the aspects we considered important in order to design the game correctly. Here's the Index:<br>

* [Game Pillars](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#game-pillars)
* [Narrative Structure](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#narrative-structure)
* [Controls](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#controls)
* [Influence System](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#influence-system)
* [Currency System](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#currency-system)
* [Research System](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#tech-or-research-tree)
* [Miracles and Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters)
* [Buildings](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)
* [Map](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#map)
* [Units](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)
* [Mythological Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts)
* [Combat System](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#combat-system)
* [Artificial Intelligence](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#artificial-intelligence)
* [Starting a Game](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#starting-a-game)
# Game Pillars
To begin with these are the fundamental Game Pillars of Mythology Parade. 
* Strategy
* Paths-choice
* Real Time
* Resource/Units management <br>

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Game_Pillars.png)<br>
_Try using zoom to clearly see each node or click [here](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Game_Pillars.png)_

# Narrative Structure
## Player Contextualization:
“It is said that only the ones who step harder are able to leave his footprints on the history’s path. Your moment of choosing has arrived: Will you let be stepped on by other faith’s believers? Will you take the initiative to avoid it seeking peace and understanding or you will be merciless to anyone who differs from your beliefs?”<br><br>
“The moment is now, the most influential of the mankind’s history are mobilizing in this inter-temporal scenario seeking to extend its influence to the ends of the earth and beyond the mankind’s memory.<br><br>
“Guided by a prophet, each religion acts following the guidelines of its God using the word of the elected prophet. Rise up champions of the earth, honour your beliefs and portray which is the only true faith for the human race”<br><br>
“You have come far, the history books of all nations around the world have already spoken of your faith, your myths, beliefs… However, there’s one last battle to be fought, the one that will decide which religions fall to the dust of time and which one will rise victorious among the rest.”

## Publisher Contextualization:
The narrative structure of our game it’s based on a last battle between the religions that have marked more the mankind and its history: From oriental Shinto to Christianism, having in between Budhism or even Greek of Egyptian mythology.<br><br>
The origin of this battle comes from the need of the human race to prove which of all the faiths is the truthful one since there has been no clearly signs from a supposed “Creator”.<br><br>
This battle takes place in an a-temporal scenario in which the most devotee individuals and [mythological beasts ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) of each religion assemble from afterlife in order to start a harsh fight.<br><br>
In this inter-generational frame each religion will chose its own strategy to extend its influence amongst the rival religions, with the aim of converting its believers to its own in order of becoming an spiritual revelation to the whole mankind in the actual temporal plane.

# Controls
Now with some game features and controls. <br>
### Isometric Tile Based
The game will be an isometric tile-based game, meaning that units will move between tiles and buildings will be built in certain tiles.

### Fog Of War
There will be fog of war, this gameplay feature will avoid the player from seeing what’s happening in certain tiles of the map that are too far from the player’s units/building view range. 
The fog of war will disappear when a unit gets near of it, releasing the view from the near tiles of the unit. The same effect will happen with buildings.

### Units Selection
Using the left-click of the mouse the player will be able of selecting the desired unit after putting the cursor on top of it.<br><br>
If the player holds the left click and drags the mouse, a selection square will be generated after the cursor, all the units that rest inside of this square will be selected in the moment that the player releases the left click. (Not for buildings)

### Buildings Selection
Using the left-click of the mouse the player will be able of selecting the desired buidling after putting the cursor on top of it.

### UI Interaction
The player will interact with the UI menus using the left-click to select each option.

### Moving Camera
If the player holds pressed the right-click of the mouse and drags it will be able to move the camera of the [map](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#map).

### Units Orders
When a player has a certain unit/s selected can indicate the destination of the unit/s by clicking in a certain point/building/unit of the [map](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#map) after putting the cursor on top of it.

# Influence System
In Mythology Parade each building has a religious influence percentage. <br>Each built building has its religious influence at 100% and also generates +10% of its religion influence every 5 seconds.
<br> A player can interfeer with this influence generation using the unit [Cleric](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units) or the building [Temple](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production).
| Temple | Cleric|
|------- | ------ |
|Decreases the influence gain of buildings in a 5 tiles radius by 10% every 5 seconds. If the same ammounts of temples are found in this radius, the effect is supressed | Cleric decreases the influence gain of a building by 5% every 5 seconds |
### Getting the influence to 0%
When a building gets its own religion influence to 0% is automatically converted to the religion who supressed the influence, being automatically added to the buildings that one player possess.

# Currency System
There exist 3 kinds of currencies in our game being: **Faith**, **Prayers** and **Sacrifices**. 
## Faith

  <img width="50" height="70" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/faith.png">

This currency is the one used to produce units and buildings. It works like the master coin for any improvement the player wants to perform into his religion.
 ### Obtaining Faith
Faith is generated every second for each player starting with a rate of: +2 faith/s. This rate can be improved by producting [monks ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#religious-units) on a [Monastery ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) as it's explained [here](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#monastery-description).

## Sacrifices
  <img width="50" height="50" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/sacrifice.png">

_Sacrifices_ are the points needed for the player to product certain unlocked nodes on the "Tech Tree" [LINK] on the "Chaotic Path". There are stablished margins that force the player to have an X amount of _Sacrifices_ in order to start producing certain stuff. See here" [LINK]

### Obtaining Sacrifices
These are the actions that provide you with _Sacrifices_ although most of them make you lose _Prayers_ too.
| Action | Sacrifices Gained | Prayers Lost |
| ------ | ----------------- | ------------ |
|1 Rival unit killed with initiative| +1 Sacrifice|-1 Prayers|
|1 [Elite unit](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) killed with initiative| +2 Sacrifice|-2 Prayers|
|1 [M. Beast](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) killed with initiative| +2 Sacrifice|-2 Prayers|
|1 Enemy [Temple](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) destroyed| +1 Sacrifice| -1 Prayers|
|1 [Encampment](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) destroyed| +2 Sacrifice| -2 Prayers|
|[Monasteries](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) can perform sacrifices instead of generating [monks](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#religious-units)| +1 Sacrifice|-0 Prayers|<br>

## Prayers
<img width="50" height="50" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/prayer.png">

_Prayers_ are the points needed for the player to product certain unlocked nodes on the "Tech Tree" [LINK] on the "Lawful Path". There are stablished margins that force the player to have an X amount of _Prayers_ in order to start producing certain stuff. See here" [LINK]

## Obtaining Prayers
These are the actions that provide you with _Prayers_ although most of them make you lose _Sacrifices_ too.

| Action | Prayers Gained | Sacrifices Lost |
| ------ | ----------------- | ------------ |
|1 rival Unit converted| +2 Prayers|-1 Sacrifice|
|1 rival [Temple](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) converted| +1 Prayers| -2 Sacrifice|
|1 rival [Encampment]( https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) converted| +2 Prayers| -2 Sacrifice|
|1 rival [Monastery ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) converted| +1 Prayers|-2 Sacrifice|
|1 rival [M. Beast](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) converted| +2 Prayers|-2 Sacrifice|
|Monasteries can perform prayers instead of generating [monks](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#religious-units)| +1 Prayers|-0 Sacrifice|

# Tech or Research Tree
Researching is performed in the [Fortress](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)Building. <br>
The Research Tree in Mythology Parade lets the player to research about:
* [Units ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)- Red Nodes
* [Buildings](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)- Blue Nodes
* [Mythological Beasts ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) - Yellow Nodes
* [Miracles or Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters) - Green Nodes
<br>
At the right top corner of each node is seen the estimated time to research each node.

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/research%20tree.png) 

_Try using zoom on the Tech Tree to clearly see each node or click [here](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/research%20tree.png)_

# Miracles and Disasters
Miracles and Disasters are unlockable actives on the _Research Tree_ which are produced on the [Fortress](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production). Depending of in which path they have been unlocked we will talk about _Miracles_ or _Disasters_<br>
Performing a miracle will increase your total [Prayers ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#prayers) and decrease your total [Sacrifices ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#sacrfices)while performing a Disaster will increase your total [Sacrifices](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#sacrfices) and decrease your total [Prayers](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#prayers).
## Miracles
|MIRACLE| EFFECT | SACRIFICES | PRAYERS | REQUIRES |
|-----|-----|-----|----- | ----- |
|Cleric Enlightment| Increase your [Cleric's](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units) influence by 5% for 2 minutes |  -3 Sacrifices |+3 Prayers | At least 30 Prayers |
|Borders Pressure| Increase your [temple's ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) influence by 5% for 3 minutes | -2 Sacrifices|+2 Prayers | At least 30 Prayers |
|Beast Tame| Gains 1 charge for a missionary to be able to convert 1 rival [M. Beast ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) into your religion| -1 Sacrifices| +1 Prayers | At least 60 Prayers | 
|Mass Conversion| Converts 5 random rival's units to your religion | -3 Sacrifices| +3 Prayers | At least 60 Prayers | 
|Forced Traition| Converts a rival's [temple ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) by choice | -3 Sacrifices | +3 Prayers | At least 60 Prayers | 
|Weakened Borders| Decreases rival's [temple ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) influence by 5% for 3 minutes| -1 Sacrifices|+1 Prayers | At least 60 Prayers | 
|Call To Arms| Converts a rival's [encampment ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) to your religion | -3 Sacrifices | +3 Prayers |At least 60 Prayers | 
|Golden Expansion| Decreases all rival's buildings influence by 5% for 4 minutes|-3 Sacrifices | +3 Prayers |At least 60 Prayers | 
|Victory| Achieves the victory for the player's religion| - | - |At least 100 Prayers | 
## Disasters
|DISASTER | EFFECT | SACRIFICES | PRAYERS | REQUIRES |
|-----|-----|-----|----- | ----- |
|Military Pressure| Decreases rival's buildings defenses by 10 |  +3 Sacrifices | -3 Prayers |At least 30 Sacrifices |
|Troops Inspiration| Increases all your troops damage by 2 | +2 Sacrifices|  -2 Prayers | At least 30 Sacrifices|
|Holy Meteor| One random rival's building gets destroyed| +3 Sacrifices| -3 Prayers |At least 60 Sacrifices | 
|Striking Fear| Reduces the defenses of a rival's building to 20 for 2 mins | +1 Sacrifices| -1 Prayers |At least 60 Sacrifices | 
|Blood Flow| Kill 5 random rival's units | +3 Sacrifices | -3 Prayers | At least 60 Sacrifices| 
|There's Room!| Duplicates one of your [M. Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) by choice| +1 Sacrifices|-1 Prayers |At least 60 Sacrifices | 
|Cold Assassination| Kills a rival's [Elite unit](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) by choice | +3 Sacrifices | -3 Prayers | At least 60 Sacrifices| 
|Animal Shelter| Kills a rival's [Mythological Beast ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) by choice|+3 Sacrifices | -3 Prayers |At least 60 Sacrifices | 
|Victory| Achieves the victory for the player's religion| - | - |At least 100 Prayers | 

# Buildings & Production 
Buildings have the main goal of expanding your controlled zone on the [map](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#map) since each player is able to build buildings on every tile of the [map](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#map). <br>
Every production is performed in the buildings, from units to [Miracles and Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters).<br>
Buildings count with: Defeses, Influence and Damage, also a Maximum cap of possible buildings built.
## Buildings Basic Stats
| BUILDING | SPRITE | DEFENSES | INFLUENCE | DAMAGE | MAXIMUM | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| <p align="center">Fortress</p> |  ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Castle_vik.PNG) <br>![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/castle_gree.PNG) | <p align="center">500</p> | <p align="center">+20%/5s</p> | <p align="center">25</p> |  <p align="center">1</p> |  | 
| <p align="center">Monastery</p>|  ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/monas_vik.png) <br> ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/monas_gree.PNG)| <p align="center">250</p> | <p align="center">+10%/5s</p> | <p align="center">15</p> |  <p align="center">5</p> |  | 
| <p align="center">Temple</p>|  ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/temple_vik.PNG) <br> ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/temple_gree.PNG) | <p align="center">200</p> | <p align="center">+10%/5s</p> | <p align="center">15</p> |  <p align="center">8</p> |  | 
| <p align="center">Encampment</p>| ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/camp_vik.png) <br> ![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/camp_greek.png) | <p align="center">350</p> | <p align="center">+10%/5s </p>| <p align="center">20</p> | <p align="center">7 </p>|  | 

## Buildings production & Description

### Fortress Description
The Fortress is the last back-line of your religion. From here you will be researching new paths for your religion on the Research Tree and producing buildings to expand your influence or your military-hand. 
The Fortress counts with 3 lines of production one for [Buildings](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production), another one for [Mythological Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts and a last one for [Miracles and Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters).
Putting it easy the fortress can be researching while producing three different type of things at the same time.
If a religion's fortress is destroyed, the religion will retire and assume its loss.
### Fortress Production
| PRODUCTION | TYPE | COST | PRODUCTION TIME | 
| ------------- | ------------- | ------------- | ------------- |
| [Monastery](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)| Building |  200 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 3 '|
| [Temple](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)| Building | 200 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 2:30 ' |
| [Encampment](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)| Building | 200 faith | 3:00 ' |
| [Mythological Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) | M. Beast | 200 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith) | 2:00' |
| Tier 1 [Miracles/Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters)| Miracle/Disaster| 300 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 3:00 ' |
| Tier 2 [Miracles/Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters)| Miracle/Disaster| 400 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 3:30 ' |
| Tier 3 [Miracles/Disasters](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#miracles-and-disasters)| Miracle/Disaster| 500 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 4:00 ' |
| Victory | Miracles/Disasters | 600 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 5:00 ' |

<br>

### Monastery Description
The Monasteries are the buildings focused on lending a helping hand on the player with his resources-gaining and also exchanging between his different currencies.
### Monastery Production
| PRODUCTION | TYPE | COST | PRODUCTION TIME | 
| ------------- | ------------- | ------------- | ------------- |
| [Monk](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#religious-units)| Unit|  20 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith) | 1:30 '|
| [Sacrifices](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#sacrifices)| Resource | 40 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 2 ' |
| [Prayers](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#prayers)| Resource | 40 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 2 ' |<br>

### Temple Description
A temple is the building in charge of producing religious-kind units.

Also, temples can be used by the player to apply pressure to the influence gaining of other religions buildings. Making it decreas by 10%/5s inside of a 5 tiles radius. <br>
_If two contrary religion's temples intersect its radius, the effect is lost_ 
### Temple Production
| PRODUCTION | TYPE | COST | PRODUCTION TIME | REQUIREMENTS |
| ------------- | ------------- | ------------- | ------------- |------------- |
| [Cleric](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units)| Unit|  150 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1:30 '| At least 10 lps|
| [Missionary](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units)| Unit | 150 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1:30 ' | Unlocked at the tree|
| [Priest](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit|  100 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1 ' | Unlocked at the tree |


### Encampment Description
The encampment is a building which principal use is producing and spawning units.

### Encampment Production
| PRODUCTION | TYPE | COST | PRODUCTION TIME | REQUIREMENTS |
| ------------- | ------------- | ------------- | ------------- |------------- |
| [Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit |  150 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1 '| None |
| [Explorer](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit|  70 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1 ' | None |
| [Pikeman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit | 150 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1:30 ' | Unlocked at the tree|
| [Assassin](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit|  100 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 1:30 ' | At least 10 cps |
| [Elite troop ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| Unit|  170 [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)| 2 ' | Unlocked 3 neutral [Mythological Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts)|
<br>

# Map
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/map.PNG)
## Basic pillars for the map
* Gameplay Symmetry: the first map will be a simple land where the player will have the same opportunities as the IA to manage it way to play against the console. Resources/Sizes/Areas are the same in each two parts of the map(Nordic/Greek).

* Defensible positions: small empty areas where the player will have each own base, this is the initial position of the player and is designed to be the most difficult area to attack. 

* Narrow passages: to make more dynamic the gameplay, the map won’t be full empty, it will have mountains, lakes and differents kind of assets to change it relieve and make it funnier to think your own tactics and strategies, although this map will only have one floor level. We will use mountain and water as non walkable assets to accomplish this objective.

* Capturing buildings: for this first idea the urban cities to conquer will not be in the map but we will have it in mind for next versions.

* Art asymmetry: for more immersion and fun the tiles/textures/props/assets of the map won’t be symmetric at all, accomplishing a symmetric gameplay design but not a simple art design.

## Technical characteristics:
* The map will be 150x150 tiles.
* Each tile is 128x64px.
* It will have two types of assets: interaction and non-interaction assets.
* It will be created with two types of tiles: walkable and non walkable tiles.

## Version 0.5 of the map
This version was just the first look of different assets and the first design of the map that will be modified in a future version.


# Units
## Combat Units
Combat Units are troops used by the players to attack or defend from the enemys. Each combat troop counts with 4 stats: Damage, Health, Range of Attack and Moving Speed.
| UNIT NAME | SPRITE | DAMAGE | HEALTH | RANGE | SPEED | DESCRIPTION |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
|<p align="center">Pikeman</p>| ![](https://d2mods.info/resources/infinitum/images/anims-amnishsoldier-animated.gif)  | <p align="center">25</p> | <p align="center">110</p> | <p align="center">1</p> | <p align="center">2</p> | A tough spear soldier very useful<br> for countering a solid front line | 
|<p align="center">Assassin</p>| ![](https://d2mods.info/resources/infinitum/images/anims-githzerai-animated.gif)  | <p align="center">15</p> | <p align="center">100</p> | <p align="center">1</p> | <p align="center">4 </p>| A quick and tricky unit specialized<br> in assassination of weak troops.| 
|<p align="center">Explorer</p>| ![](https://d2mods.info/resources/infinitum/images/anims-razorangel-animated.gif)  | <p align="center">5</p> | <p align="center">80</p> | <p align="center">1</p> | <p align="center">6 </p>| A very useful scouting unit, perfect for infiltrating<br> on enemy's territory and peeking about them "affairs"
|<p align="center">Priest</p>| ![](https://d2mods.info/resources/infinitum/images/anims-wizard3-animated.gif)  | <p align="center">20</p> | <p align="center">130</p> | <p align="center">2</p> | <p align="center">2</p> | Following its beleifs this cleric jumps <br>into the battlefield ready to stomp his enemies from distance|
|<p align="center">Footman</p>| ![](https://d2mods.info/resources/infinitum/images/anims-barbarian1sword-animated.gif) <br> ![](https://d2mods.info/resources/infinitum/images/anims-upperclasstowniemale-animated.gif)  | <p align="center">20</p> | <p align="center">130</p> | <p align="center">1</p> | <p align="center">2</p> | A solid soldier ready to tank any enemy damage in the frontline |
|<p align="center">Elite Troop</p>| ![](https://d2mods.info/resources/infinitum/images/anims-mercykiller-animated.gif) <br>![](https://d2mods.info/resources/infinitum/images/anims-godsmanguard-animated.gif)| <p align="center">25</p> | <p align="center">200</p> | <p align="center">1</p> | <p align="center">1</p> | This guy really sets the enemy's hearts in fear.<br> The perfect unit with no Weaknesses.


## Religious Units
Religious Units are units which them main goal is to influence rivals units and buildings to become one of yours.
| UNIT NAME | SPRITE | HEALTH| EFFECT |
| ------------- | ------------- | ------------- | ------------- |
|<p align="center">Monk</p>|![](https://d2mods.info/resources/infinitum/images/anims-arundel-animated.gif)|<p align="center">1</p>|If wandering in a 3 tiles radius of a monastery,<br> it increases the total [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)/second generation by 0,5|
|<p align="center">Cleric</p>|![](https://d2mods.info/resources/infinitum/images/anims-reverendbrotherpoquelin-animated.gif)|<p align="center">100</p>|Influences a rival building by decreasing its<br> influence by 5% every 5 seconds|
|<p align="center">Missionary</p>|![](https://d2mods.info/resources/infinitum/images/anims-dustmanmale-animated.gif)|<p align="center">80</p>|Is able to convert an enemy unit in one of the player's if the unit<br> is below 30% of its health. Can perform this action 2 times before retiring|

### Leveling System
All units unless for the [Elite](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) ones and [Mythological Beasts ](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) have 3 levels, each unit can level up by killing a certain amount of enemy units or destroying X enemy buildings. <br><br>
Each level has a specific amount of XP to be filled. Once the XP for the current level is filled the player is able to promote a unit, upgrading its stats. <br>

#### Gaining XP
| Action | XP Gained |
| ----- | ---------- |
| Killing an enemy unit | +300xp |
| Destroying an enemy building | +500xp | <br>
| Converting an enemy unit | +300xp |
| Converting an enemy building | +500xp | <br>

#### Upgrading Units

| UNIT | LVL 1 | LVL 2 | LVL 3 |
| ---- | ----- | ----- | ----- |
| [Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| 3000xp <br> +10 HP | 6500xp  <br> +5 DMG | 9500xp  <br> +10 HP |
| [Pikeman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| 3000xp  <br> +1 SPD | 6000xp  <br> +10 HP | 9500xp  <br> +5 DMG |
| [Assassin](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| 3500xp  <br>+5 DMG | 6500xp  <br> +10 HP | 9500xp  <br> +1 SPD |
| [Priest](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)| 3000xp  <br> +10 HP | 6000xp  <br> +10 HP | 9500xp  <br> +5 DMG |
| [Cleric](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units)| 3000xp  <br> +2% Influence | 6000xp  <br> +2% Influence | - |
| [Missionary](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design/#religious-units)| 3000xp  <br> +10 HP  | 6000xp  <br> Can convert units below 35% HP | - |

# Mythological Beasts
Mythological Beasts are units that can be produced by the [fortress](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production) and its main use is to apply passives on a certain tile-radius around them.
## Greek Mythological Beasts
| UNIT NAME | SPRITE | HEALTH| EFFECT |
| ------------- | ------------- | ------------- | ------------- |
|<p align="center">Cyclop</p>| ![](https://d2mods.info/resources/infinitum/images/anims-cyclops-animated.gif)|<p align="center">150</p>|Raises all ally buildings defense by 50 in a radius of 1 tile|
|<p align="center">Minotaur</p>| ![](https://d2mods.info/resources/infinitum/images/anims-minotaur-animated.gif)|<p align="center">40</p>|Decreases all enemy units Health by 20 in a 3 tiles radius| <br>
|<p align="center">Chimaera</p>|![](https://d2mods.info/resources/infinitum/images/anims-chimera-animated.gif)| <p align="center">100</p>|Raises all ally units health by 20 in a 3 tiles radius|
|<p align="center">Harpy</p>|![](https://d2mods.info/resources/infinitum/images/anims-harpy-animated.gif)|<p align="center">30</p>|Increases all ally units damage by 5 in a 4 tiles radius|
|<p align="center">Centaur</p>|![](https://d2mods.info/resources/infinitum/images/anims-bariaur-animated.gif)| <p align="center">60</p> |Reduces influence of enemy buildings in a 3 tiles radius|

## Nordic Mythological Beasts
| UNIT NAME | SPRITE | HEALTH| EFFECT |
| ------------- | ------------- | ------------- | ------------- |
|<p align="center">Jotnar</p>|![](https://d2mods.info/resources/infinitum/images/anims-frostgiant-animated.gif)|<p align="center">150</p>|Raises all ally buildings defense by 50 in a radius of 1 tile|
|<p align="center">Draugar</p>|![](https://d2mods.info/resources/infinitum/images/anims-sarevok-animated.gif)|<p align="center">40</p>|Decreases all enemy units Health by 20 in a 3 tiles radius|
|<p align="center">Fäfnir</p>| ![](https://d2mods.info/resources/infinitum/images/anims-greaterwyvern-animated.gif)|100</p>|Raises all ally units health by 20 in a 3 tiles radius|
|<p align="center">Mare</p>| ![](https://d2mods.info/resources/infinitum/images/anims-shadow-animated.gif)|<p align="center">30</p>|Increases all ally units damage by 5 in a 4 tiles radius|
|<p align="center">Valkyrie</p>| ![](https://d2mods.info/resources/infinitum/images/anims-blackhalfdragon-animated.gif)|<p align="center">60</p>|Reduces influence of enemy buildings by 10 every 5 seconds in a 3 tiles radius|

# Combat System
Following, here is how will work the running of certain entities being engaged in combat <br>
### Effectiveness Chart
First, it exists some kind of Rock-Paper-Scissors in a combat of a unit Vs another unit. In which: <br><br>
[Pikeman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)> **[Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)** > [Assassin](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) <br>
[Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) > **[Assassin](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)** > [Priest](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)<br>
[Assassin](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) > **[Priest](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)** > [Pikeman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) <br>
[Priest](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) > **[Pikeman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)** > [Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units) <br>

Attacking a unity you are strong against will provide your unit with a x2 on Damage.<br><br>
Attacking a unity you are weak against will penalize your unit with a /2 on Damage. <br><br>
Attacking a unity you are neutral against not buff/debuff will be applied to the fight.<br><br>

<p align="center">
  <img width="400" height="400" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Effectiveness.png">
</p>


## Unit VS Unit
Flowchart that shows how a fight between two rival units will work:<br>
It is clear that if two units are engaged in combat, they won't change its focus to another unit which started to attack them later until they defeat the one in which the focus has been set at the start of the fight.
<p align="center">
  <img width="600" height="600" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Unit_combat.PNG">

## Unit VS Building
As this flowchart shows, when attacking an enemy building, your unit will receive the building base damage each time the building receives damage until your unit dies, the building is destroyed or you order the unit to stop attacking.
<p align="center">
  <img width="600" height="600" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/building_combat.PNG">

## Unit VS Mythological Beast
Since [Mythological Beasts](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#greek-mythological-beasts) are unable to damage other units and are only radius-passive providers a fight with them will conclude or your units being unable to kill the Beast or actually killing it.
<p align="center">
  <img width="310" height="440" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/beast_combat.PNG">

# ARTIFICIAL INTELLIGENCE
When it comes to AI, in Mythology Parade, it will be chosen a random path to which the AI must stick to and try to research the whole path. From there, each time the AI has the necessary resources to produce something it will produce it. <br> <br>
Since we're not AI experts it rests to be seen which things are needed to change about this in the future.
## Combat AI
<p align="center">
  <img width="580" height="440" src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/Design/Combat%20AI.PNG">
</p>

# Starting a Game
At the beginning of the game, each religion starts with:
* 1 [Footman](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)
* 1 [Explorer](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#units)
* 1 [Fortress](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)
* 1 [Temple](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)
* 1 [Encampment](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#buildings--production)
* 500 of [faith](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#faith)
* 0 [Sacrifices](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#sacrifices)
* 0 [Prayers](https://github.com/Misioneros-Studio/Mythology-Parade/wiki/Design#prayers)
