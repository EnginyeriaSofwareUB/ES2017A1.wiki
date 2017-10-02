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

# Environment
The game occurs on a randomly decided map from a map pool. Each map is formed by a grid with cells where a unit can be moved or where's a object, wall or a map obstacle. The map has one initial zone to spawn the inital units at the start of the game. <br /><br />
Each map tries to represent a scenario of the future.<br /><br />
The camera of the games will be isometric and each player will be seeing all the map and units from his side. When change turn the camera will rotated to the view of the other player so he can see all the map.<br /><br />



# Units
There are 4 types of unit (for now).
* Defender: High health, low movement, low attack unit. It's special ability is to deploy barriers that will protect its teammates.
* Healer: Low health, medium momevent, low attack unit. It's special ability is to heal its teammates.
* Melee attacker: Medium health, high movement, hight attack unit. It's special ability is not yet defined.
* Ranged attacker: Low-medium health, medium movement, medium attack unit. It's special ability is not yet defined.


# Interface

**Main Menu**
<a href="http://es.tinypic.com?ref=33tk00y" target="_blank"><img src="http://i66.tinypic.com/33tk00y.png" border="0" alt="Main Menu"></a>

**Loading Screen**
<a href="http://es.tinypic.com?ref=4he9gj" target="_blank"><img src="http://i68.tinypic.com/4he9gj.png" border="0" alt="Loading Screen"></a>

**Options Menu**
<a href="http://es.tinypic.com?ref=szd8wz" target="_blank"><img src="http://i63.tinypic.com/szd8wz.png" border="0" alt="Options Menu"></a>

**Ingame Screen**
<a href="http://es.tinypic.com?ref=294m4hg" target="_blank"><img src="http://i67.tinypic.com/294m4hg.png" border="0" alt="Ingame Screen"></a>

