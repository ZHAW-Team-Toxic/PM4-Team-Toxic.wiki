# Tiled

Tiled is a map-editor used to create maps through spritesheets. It acts like a screenviewer like in unity where you can see in realtime how the map will look like with the diffrent tiles. This following page will give some insights and learings with this editor. It is not meant to substitute for the wiki which is still the main source of information: https://doc.mapeditor.org/en/stable/

## Concepts

This are the base concepts to understand when working with tiled.

Layers
- Tile-layers
- Object-layers
Spritesheets
Tiles
Tilesets
Terraintsets
Automap
Properties
- Tile properties
- Tileset properties
- Object properties

Files
- PNG
- TMX
- TSX

## Layers

Layers are stacks of canvasas where the tiles reside in. You can imagine it like a stack. In this example you can see a set-up.

### Tile-Layers

bottomLayer: Background-tiles like grass, water, dessert, etc.
decorationLayer: Sprites which are only meant to decorate.
resourceLayer: Resource-sprites which act as the resources later in game.
buildingLayer: A layer for ONLY buildings which are generated when loading the map initially (static).
enemieLayer: A layer for ONLY enemies which are generated when loading the map initially (static).

![image](https://github.com/user-attachments/assets/6e73d046-cee9-4f7b-ae72-b87440bfe301)

**Static vs dynamic**

This is very important. The only properties (which I will cover later) that you should set are values which will not change during the game (tile is spawnpoint, buildable, traversable). Every value that is dynamic needs to be managed in some way by the game-logic.

### Object-Layers

Object-Layers are layers which are used to further define objects on a map which will be interacted with during the game (doors which should open under certain conditions, NPC-paths, bigger regions for movement) THey are more flexible than setting properties on individual tiles.

## Spritesheets

Spritesheets are the basic collection of YxY pixels of images which are used in the game. They mostly have some connection with eacht other (animations or tiles are meant to be placed next to each others) The most standart format is as a PNG. When starting tiles / creating a new project and map they need to be laoded into tiles to create tsx-files (covered later). They hold meta data for one spritesheet (properties, path to the PNG, etc.)

## Tiles

XXXX

## Tilesets

Basically tilesheets are sprite-sheets loaded into tiled. They can be rearranged and generally edited. They act as a in between sprite-sheets and tiled an are used like a paint-table where you can selet tiles to be brushed onto the map. They also have a distinct file-type TSX.

## Terrainsets

Terrainsets are a collection of tiles which are meant to be placed together. Normally tiles need to be brushed onto the map. But with terrainsets you can design combinations of tiles together which always need to be placed together (sometimes tiles are painted indvidually but meant to be palced together to make a bigger pictuer like a house or a beach). This way you can make i easier for yourself to paint whole terrains and not placing eacht tile individually.

## Automap

Basically a way define rules how tiles are placed automatically. Or how to exchange certaint tiles with other tiles. (still need to look into that how usefull that is for us)


## Properties

Properties are datatypes you can add to certain objects. They can add more meaning and can also checked via game logic.

### Tile properties

Properties of a tile looked at individually. IMPORTANT in tiles it is not possible to set properties to individuall tiles. It's only possible to define properties on tilesheets which then can be placed on the map resulting in having those properties.

### Tilesheet Properties

Properties of a whole tilesheet (sprite-sheet laoded into tiled). They need to be set in the tilesheet-window.

### Object properties

Properties of objects. A bit more flexibale then the proeprties of tiles.

## FIles

### PNG


### TMX


### TSX



# Naming Conventions Tiled


- TSX