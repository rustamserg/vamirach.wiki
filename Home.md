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
  * Valuables be crafted from collected resources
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
  * Will I know what is located on adjusted cells?
      * Yes
* The character is prehistoric man. Always in the middle of the screen.
* Few first goals are to craft a weapon, to hunt a deer, to make a fire, to cook a food
* The game is turn based
  * What will happen after turn end and before my next turn?
    * Enemy turn
* The character can spend a turn to move to adjasted hexagon, or to do a context dependent action on a current hexagon
  * Is it gonna be some action points for that?
     * Feel like action points are redundant. More like move and action at once, or move then action and you can spend action as move - DnD like
* Possible actions on a hexagon are : collect, use and attack
  * Use means crafting?
    * Use fire to cook, use anvil to make a sword, etc. In wide sense - yed. Like crafting food :) Or open door, setup/arm trap.
* Collect is low priority action, executed when there is nothing to use or attack. Example: pick up a stone
  * Is it done automatically?
    * I would prefer to minimize user input needed
* Use is medium priority action, executed on an object if there is nothing to attack. Example: use a fire to cook
  * Can it be many different actions for use?
     * Better not. One use-trigger per hexagon.
* Attack is high priority action, executed on an enemy or prey in a hexagon
  * What does it mean high priority?
     * If a wolf gets into hexagon with fire, action on that hexagon will be atack wolf, not use fire. Because attack have higher priority than use



Core gameplay
* The game world is presented as field of hexagons
* The game is turn based
* The character is prehistoric man. Always in the middle of the screen.
* The character can spend a turn to move to:
** Move to neighbour empty hexagon
** Do an action on non-empty neighbour hexagon
* Up to 6 neighbour hexagons are interactive. Others are not
* There are 5 rows of hexagons on screen, containing 5 hexagons each
** 3 rows of 5 full hexagons
** 2 rows of 4 full and 2 half-hexagons
* Few first goals are:
** To craft a weapon
** To hunt a deer
** To make a fire
** To cook a food
* Those goals are achievable through actions on hexagons:
** To pick a stick, a liana, and a sharp stone
** To attack a deer
** To pick up a wood for the fire
** To cook a meat of the deer on the fire
* Picked up items are put into inventory
** Inventory is 5×5 grid of square slots
** One item per inventory slot
** Can craft simple items in the inventory

UI
* There is a button to show and hide inventory
* There are meters of health, hunger and fatigue
