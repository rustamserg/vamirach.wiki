Welcome to the PuzzleRPG wiki!

# Overview
* PuzzleRPG is turn based smartphone roguelike
* Target audience are RPG fans in public transport, playing with 1 hand
* The game should have simple visuals but deep gameplay - nearly like MUDs of the past
* The goal of the game is to survive as long as possible in randomly generated world
  * Escalating difficulty ensures that survival is challenging
  * It is theoretically impossible to survive for long time
  * Yet, earlier sessions help to progress in later sessions somehow, skipping early steps
    * Cool way is to let player to find a ruined base from previous session with something left
* The gameplay is about collecting resources, crafting valuables and fighting enemies
  * Resources can be collected from the very beginning
  * Valuables are crafted from collected resources
  * Enemies can be defeated with weapons crafted from resources
* To survive, the character must fulfil primary needs (to eat, to sleep, to heal injuries)
  * The character becomes tired without sleep, hungry without food, and needs to heal damage taken
  * Primary sources of food are collecting and hunting
  * It's harder and harder to aquire enough food as the game progresses
  * It's only possible to rest near fire at night, as animals afraid of fire
  * The amount of tiredness removed depends on safety of the place (having walls, roof etc)
* The difficulty escalates over time, so the only way to survive is to develop more and more advanced tools
  * The tools are ranging from weapons like spear to garden tools like shovel

# Core gameplay
* The game world is presented as field of hexagons
* The game is turn based
  * No action points. One turn - one action
  * Enemy turn always follows player's turn
* The character is prehistoric man. Always in the middle of the screen.
* The character can spend a turn to move to:
  * Move to adjacent empty hexagon
  * Do an action on non-empty adjacent hexagon
* Up to 6 neighbour hexagons are interactive. Others are not
* There are 5 rows of hexagons on screen, containing 5 hexagons each
  * 3 rows of 5 full hexagons
  * 2 rows of 4 full and 2 half-hexagons
* All content of on-screen hexagons is visible
* Few first goals are:
  * To craft a weapon
  * To hunt a deer
  * To make a fire
  * To cook a food
* Those goals are achievable through actions on hexagons:
  * To pick a stick, a liana, and a sharp stone
  * To attack a deer
  * To pick up a wood for the fire
  * To cook a meat of the deer on the fire
* Picked up items are put into inventory
  * Inventory is 5×5 grid of square slots
  * One item per inventory slot
  * Can craft simple items in the inventory
* Any item from inventory can be taken to hands
  * This affects an action triggered by interacting with a hexagon
  * For example, clicking on an empty hexagon with a stone in hand is to put the stone in the hexagon
* There is a map
  * It is initially covered by fog of war

#UI
* There are meters of health, hunger and fatigue
* There is an item that is in hands currently
* Therr is a butyon to show and hide map
* There is a button to show and hide inventory
* Inventory is a separate UI
  * Advanced info (like armor weared) to be shown in inventory screen only

#Story
* The character is an ambitious prehistoric man
* His mission is to pioneer an uninhabited island
* Others tried this mission before and failed. Whatever left after them may help
  * Note: It may be good idea to not kill those who failed, but make them run away on a boat instead

#Layout
![Layout](http://s13.postimg.org/vwhn8420n/Screenshot_2015_11_01_15_50_55.png)