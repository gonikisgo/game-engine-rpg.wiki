The goal of the project is to make Role-Play-Game engine in Java as part of university work. Making this project will help understanding how to work with OOP and GUI in Java.

 

**_Project manual_**

**About engine**

2D RPG engine give you an opportunity to create your own Role-Play-Game. Each level can be created with levels’ constructor. Also, game engine support loading game’s objects with their properties and locations on map from ._json_ file. In the end of the game RPG engine will create an output _.json_ file with all objects’ actual logs.

<img width="912" alt="constructor" src="https://user-images.githubusercontent.com/90570915/176953105-0efff3d7-d79b-4a20-b84a-f3f68f122f30.png">

**Levels’ constructor options:**

- You can choose level biom (snow or forest).
- You can choose level type (basic level or boss level).
- You can choose where all majority objects will be located on map.

**Levels’ constructor controls**

- Use your mouse to choose an option in the constructor window’s menu.
- Click on a tile on the map to place an object.

**About game process**

This project gives you a classical 2D RPG experience. The main plot is to save friendly NPCs from monsters. By passing ordinary levels you are get closer to final level, where you will have a chance to fight with the final boss and in case of winning - save elves.

 

**_You - as a player:_** 

* Can earn coins and buy weapon on each level.
* Can collect potion on the map, which will increase weapon’s damage during the current level.
* Can find more coins in hidden places, you can open them with the keys. That can be collected from the map.

_Also:_

* Some elves can heal you.
* Your XP always increase by one on new level.

**Game objects info:**

\- Player's health is a bar, which is located on the top of the window.

\- Coins are located on the map, have different value. Player can buy different weapon with them through game menu. 

\- There are two weapons in the game: a sword and a big sword, the difference between them is in damage. Big sword deals 2x damage, then normal sword.

\- Potion is an object, player can use every potion only one time, it will increase player's health.

\- Key can open any door, but only one time.

\- Door is a static object on the map, can be opened with key.

\- Tree is an object, that player can't pass through.

\- Water is an object, that player can't pass through only on forest biom. On Snow biom water will become an ice, and player can move on it.

_Mobs info_

_-_ Elves can help player by healing him, but not all elves will do it.

\- There are two monsters' types in the game: normal monster and boss monster, the difference between them is in damage. Boss monster have higher damage, then normal monster. Player can meet boss monster only on the last level.

 

**End of the game:**

When fight with the final boss is happened, the game is over - you will get screen notification. If the boss is defeated - the elves are saved, you win! If you got killed during the fight - elves weren’t saved, you lost.

 

**Game controls**

To create level with levels' constructor and start new game - press New game.

To load an existing game - press Load game.

<img width="752" alt="menu" src="https://user-images.githubusercontent.com/90570915/176953305-8cc33ba1-9187-4ace-8769-b71bfacd9dca.png">

<img width="912" alt="game" src="https://user-images.githubusercontent.com/90570915/176953743-7b24f5c5-0fa5-4db5-bed8-d4e5072d48b3.png">

Walk

* **W** – go up
* **S** – go down
* **A** – go left
* **D** – go right

Fight

* **↑** – attack up
* **↓** – attack down
* **←** – attack left
* **→** – attack right

All other control is available through game window’s menu

* **P** – selecting weapon from inventory
* **O** – selecting weapon from the shop
* **Enter** – accept weapon buying
* **Y** – save game and exit