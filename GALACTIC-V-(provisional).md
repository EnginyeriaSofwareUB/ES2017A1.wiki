# Introduction
Galactic V is a turn based local multiplayer game. <br />
Each team starts with 5 units and the goal is to destroy all the enemy units. The theme of the game, is a military future with weapons, lasers...

# Mechanics
The game begins with an empty map (without units). Both must select in the select Screen the types of units they want to spawn. The maximum number of units will be determined by the map. These units will spawn randomly within their base, which will be a small area around a HQ building. 
Each player starts with 1 energy out of maximum. Each turn this energy will increase by 1 giving the player more actions during their turn. Will be increasing until reaches the maximum.<br /><br />
Each unit has different costs for each action. The turn ends when you either run out of time or energy. A player can also decide to surrender the game early. The time will be set 1-2 minutes so the players can think strategies and carry them out. <br /><br />
The player can collect some power-ups. This power-ups can effect alies or enemies. We have different effects so when they spawn in the map, the player will know which one is. This effect will be chosen randomly once it appears. When one of the players takes it, it will apply its effect and disappear. Some of their effect will be as follow: <br /><br />

* Heal all units
* Spawn a new random unit
* Damage all enemies
* Create a new cover.
* ...

To win, the player has to kill all the enemy units. <br /><br />

Here you can see a diagram of how a turn will develop during the game:

**Turn Diagram**
![Turn](https://i.imgur.com/pK5NZFj.png)

# Controls/How to play

* Camera Movement
    * The player can move the camera with the keys w,a,s,d to go down, up, right and left.
    * When the mouse is close to the border will move in that direction.
    * Use scroll wheel to zoom out or in.
* Unit selection
    * For selecting one unit the player use the left click to select that unit. 
* Actions
    * The key numbres 1-4 will be use to select the action to make. Move, attack, deffend or heal.
    * When the action is selected they will use the left click to select the cell, enemy or ally to do the action.
    * To cancel the action use the right clik or the key escape.

# Map & Enviorment
The game occurs on a randomly decided map from a map pool. Each map is formed by a grid with cells where a unit can be moved or where's a object, wall or a map obstacle. The map has one initial zone to spawn the inital units at the start of the game. <br /><br />
Each map tries to represent a scenario of the future. The camera will show a small section of the map. This section can be zoomed. Currently, the camera is fixed and centred and the map is rotated a little bit to deliver 3D feeling, except it's actually 2D.<br /><br />
An object, cover for example, can be only placed in a empty cell and can be destroyed by enemy units if it was created by ally units and by both if it was a map cover. Also a cover can be full or a half protection. If it's full, there will be a 100% chance of hitting it and protecting the unit. If it's half, there will be a 50-50% chance of hitting either the unit or the cover.

# Units & Abilites
There are 4 types of unit (for now).
* Defender: High health, low movement, low attack unit. It's special ability is to deploy barriers that will protect its teammates. It has the ability of creating new covers.
* Healer: Low health, medium momevent, low attack unit. It's special ability is to heal its teammates.
* Melee attacker: Medium health, high movement, hight attack unit. It's special ability is to attack several units in a larger range.
* Ranged attacker: Low-medium health, medium movement, medium attack unit. It's special ability it's an attack that pierce all units in the same line.

If a player choses to put a unit in defense mode, this unit can no longer perform any other action.
# Interface

We have 6 screens:
* Main menu
* Options Menu
* Credits
* Unit & Map Selection
* Loading Screen
* Game 

**Main Menu**
<a href="http://es.tinypic.com?ref=33tk00y" target="_blank"><img src="http://i66.tinypic.com/33tk00y.png" border="0" alt="Main Menu"></a>

**Loading Screen**
<a href="http://es.tinypic.com?ref=4he9gj" target="_blank"><img src="http://i68.tinypic.com/4he9gj.png" border="0" alt="Loading Screen"></a>

**Options Menu**
<a href="http://es.tinypic.com?ref=szd8wz" target="_blank"><img src="http://i63.tinypic.com/szd8wz.png" border="0" alt="Options Menu"></a>

**Game Screen**
![Game Screen](https://i.imgur.com/pvTVeBG.jpg)