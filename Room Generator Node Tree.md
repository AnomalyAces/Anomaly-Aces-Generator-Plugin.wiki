```table-of-contents
title: 
style: nestedList # TOC style (nestedList|nestedOrderedList|inlineFirstLevel)
minLevel: 0 # Include headings from the specified level
maxLevel: 0 # Include headings up to the specified level
includeLinks: true # Make headings clickable
debugInConsole: false # Print debug info in Obsidian console
```
## WorldEnvironment
Default world environment to give the world some pop while generating the rooms. Feel free to edit or remove this node from the Room Generator by making the children editable

## DirectionalLight3D
Default light source on the room generator to illuminate the rooms being generated. Feel free to edit or remove this node from the Room Generator by making the children editable

## GridMap
This is a grid map that the generator uses to determine what kinds of cells should be placed where. This should remain hidden unless you are trying to see where the cells should be placed. This should not be removed as its needed for the generation to work

## RoomMesh
This Node3D has a script attached that determines how to build the generator cells that is defined in the [[Room Cell Scene]]. This will be the parent for each generator cell that is created for your world

## DemoCharacter
This is a node of type CharacterBody3D and it defines the what the game player scene will be. The one added is a very simple one with minor collision detection. This should be replaced with the scene of your character you have designed for your game
