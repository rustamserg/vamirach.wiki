Welcome to the PuzzleRPG wiki!

# Overview
* PuzzleRPG is turn based smartphone roguelike
* Target audience are RPG fans in public transport, playing with 1 hand
* The game should have simple visuals but deep gameplay - nearly like MUDs of the past
* The goal of the game is to survive as long as possible in randomly generated world
  * So eventually the character will always die. Which gameplay feature will guarantee it?
     * Escalating  difficulty. Eventually you run out of food etc
* The gameplay is about collecting resources, crafting valuables and fighting enemies
  * Can resources be collected from the beginning?
     * Yes
  * Can valuables be crafted from collected resources?
     * Yes
  * Can enemies be defeated with weapons crafted from resources?
     * Yes
* To survive, the character must fulfil primary needs (to eat, to sleep, etc)
  * So the character should have tiredness, feel starvation to die or become weak in time?
     * Yes
  * Where does the character find the food?
     * Collect vegetables and fruits, hunt deers etc
  * Where and how the character can have a rest?
     * Probably there are safe places on the map, like caves
  * Will I need more and more food over the time?
     * Don't think so. Instead, it's harder and harder to get enough food
* The difficulty escalates over time, so the only way to survive is to develop more and more advanced tools
  * The tools means weapons and something to gather more food?
     * Spear, Shovel, Bow, Torch, Mace, Mining tools, Fishing pole, ...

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