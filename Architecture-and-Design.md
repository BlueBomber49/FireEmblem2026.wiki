# Fire Emblem Architecture and Design

## Background
Fire Emblem is a singleplayer turn-based tile tactics game. 

## Major Components
### Maps and Levels
Levels are controller classes containing map data and unit state. Maps are made up of a data layer that includes vertex data for various terrain types to shift the tile-picking work from the developer to the codebase, while we leverage the builtin Godot classes for tile based maps generated from that data layer for the visual components and unit interactions in Level.

MapData holds the vertex layers of the map and the data used to instantiate units.
Levels can be serialized and deserialized to and from JSON for human readability and portability. 
Unit movement is also currently calculated here since movement requires terrain data.
```
Level
	MapData
		MapLayersData
			[MapLayer]
		units (reference)
	units (state)

	toTscn() (view)

Level -> toTscn() -> level .tscn file includes the components drawn by the game engine
```
### Units
Units are split into visual, state and reference data classes. Stateful units are instantiated and stored by Level from information in map data.

### Gameplay Loop
Players move their units until all of their units have taken an action. Once all of a player’s units have moved, their turn ends and the game moves to the next player. Players may be controlled by the actual human player or an AI.

### User Interface
User interface components include the main menu, unit action menu, movement overlays and battle forecast. 

***

* Reliability - The game is simple enough at the moment that although much of the functionality is currently concentrated in a few classes everything works consistently. To make testing easier and the architecture simpler we may further flatten or expand each classes’ responsibilities to separate and/or consolidate concerns in a more logical way. 

* Performance
* Functionality
* Competitiveness
* Compatibility
* Lifespan 
* Deployment
* Support
* Cost
