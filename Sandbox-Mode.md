# Mechanics
Try out all the available base functions to figure what the do.
* These basic functions should do things like move the minions, make them hold on to rocks and levers etc.
* The basic functions, and its parameters, will also have metasyntactic names, names that means nothing, like "blorg(baz)", "aznic(rox)", "foo()" etc.
* The basic functions can be combined to become new functions with names given by the player.

# Maps
* This game mode will consist of a single map with samples of all possible interactive objects for the player to experiment.
* The complexity of the interaction should scale as the main game progresses
* The amount of interactive objects should increase as the game progresses

# Characters
* A representation of the main character somewhere, the elf or the necromancer
* All the available, already discovered, minions scattered around the map
* The goal of each player is to took his/her main character throughout the map

# Items
* Movable rock
* Lever
* Ropes/chains to be pulled
* Buttons
* Ropes to be cut
* <More?>

# Base Functions
Low-level methods, built-in.

## Actions
- Move (`Metasyntactic: Square`)
- Hold / Collect (`Metasyntactic: Circle`)
- Jump (`Metasyntactic: Triangle`)
- Mutate / Transform / Instantiate (`Metasyntactic: Cross`)
- Idle / Sleep / Delay
- Rotate around axis
- Find the closest object of type

## Parameters
- Location
- Rotation (around axis)
- Direction
- Object

# Custom Functions
High-level methods, created by each player while in sandbox mode.