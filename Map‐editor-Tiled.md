# Tiled Map Editor Wiki

Tiled is a map editor used to create maps through spritesheets. It functions similarly to a screen viewer (like in Unity), allowing you to see in real time how the map will look with the different tiles. This page provides insights and learnings with this editor. Note that it is not meant to substitute for the official [Tiled documentation](https://doc.mapeditor.org/en/stable/), which remains the primary source of information.

---

## Concepts

Understanding the following core concepts will help you effectively work with Tiled:

- **Layers**
  - Tile Layers
  - Object Layers
- **Spritesheets**
- **Tiles**
- **Tilesets**
- **Terrainsets**
- **Automap**
- **Properties**
  - Tile Properties
  - Tilesheet Properties
  - Object Properties
- **Files**
  - PNG
  - TMX
  - TSX
  -JSON

---

## Layers

Layers in Tiled can be thought of as stacks of canvases where the tiles are placed. The order in which layers are rendered is important since they are drawn from the bottom (layer 0) upward.

### Tile Layers

Below is an example setup for tile layers:

0. **bottomLayer**: Contains background tiles like grass, water, desert, etc.
1. **decorationLayer**: Contains decorative sprites.
2. **resourceLayer**: Contains resource sprites that act as in-game resources.
3. **buildingLayer**: Contains buildings that are generated when the map is loaded (static).
4. **enemyLayer**: Contains enemies that are generated when the map is loaded (static).

**Important:**
- Layers are rendered in order starting with layer 0. This means that each layer is drawn on top of the previous one.
- When rendering, be cautious about drawing on lower layers (like the bottomLayer) because it is generally not recommended. Instead, manage drawing through the render method to ensure proper layering.

**Static vs. Dynamic:**
- **Static Data:** Only include values (like spawn points, buildable areas, or traversable tiles) that remain constant throughout the game.
- **Dynamic Data:** Any values that change during gameplay should be managed separately via the game logic (dmg, health, range, etc.).

**Creating Layers vs. Rendering Layers:**
- When a map is loaded, all layers are rendered as defined in the TMX file. However, adding sprites to these layers at runtime is either not possible or not recommended.
- Dynamic sprites that are updated during gameplay should be rendered within the game’s render function. This requires maintaining a separate state to ensure persistence and proper order.
- **Tip:** Use properties only for static values; game state data should be handled by the game logic.

### Object Layers

Object Layers are used to define interactive elements on the map, such as:
- Doors that open under certain conditions.
- NPC paths.
- Larger regions defining movement areas.

Object Layers are more flexible than setting properties on individual tiles and allow for richer interactions during gameplay.

---

## Spritesheets

Spritesheets are collections of equally sized images (tiles) arranged in a grid, typically stored in a PNG file. They serve as the base for creating tilesets in Tiled.

- **Usage:** When starting a new project or map, you load your spritesheets into Tiled.
- **Conversion:** The spritesheet is converted into a tileset by creating a TSX file, which holds metadata such as properties and the path to the PNG.

---

## Tiles

Tiles are the individual images extracted from a spritesheet. In Tiled, you define a tile's properties within the tileset. Each tile can represent terrain, objects, or other in-game elements.

> **To Do:** Expand this section by detailing how to define tile properties, how to manage animations (if applicable), and examples of common tile configurations.

---

## Tilesets

Tilesets are essentially spritesheets that have been imported into Tiled. They allow you to:
- Rearrange or edit tiles.
- Act as an intermediary between the raw spritesheet and the map.
- Serve as a “palette” from which you can brush tiles onto your map.

Tilesets are saved as TSX files.

> **To Do:** Consider including instructions on how to create a tileset from a spritesheet and how to adjust tile spacing, margins, and other settings.

---

## Terrainsets

Terrainsets are collections of tiles that are designed to be placed together to form larger, coherent scenes (e.g., houses, beaches). Instead of manually placing individual tiles, terrainsets let you paint entire terrains with predefined combinations of tiles.

> **To Do:** Provide examples of terrainset usage and best practices for creating cohesive terrain combinations.

---

## Automap

The Automap feature allows you to define rules for automatically placing tiles or replacing certain tiles with others based on specific criteria. This can streamline the process of designing large maps by automating repetitive tasks.

> **To Do:** Expand this section with details on how to set up Automap rules, examples of common use cases, and any limitations or tips for effective use.
             Also need to dive deeper on how it works.


---

## Properties

Properties in Tiled are used to add extra metadata to tiles, tilesets, and objects. This metadata can then be accessed and interpreted by your game’s logic (such as isSpawn, nontraversable, buildable etc.).

### Tile Properties

- **Definition:** Properties assigned to a tile as part of the tileset.
- **Note:** Individual tiles cannot have properties unless they are part of a tilesheet; properties are defined for the entire tileset and then inherited by tiles when they are placed on the map.

### Tilesheet Properties

- **Definition:** Properties that apply to the entire tilesheet (or spritesheet) loaded into Tiled.
- **Usage:** Set these in the tilesheet window to provide global metadata for all tiles in that spritesheet.

### Object Properties

- **Definition:** Properties assigned to objects placed on object layers.
- **Usage:** These are more flexible than tile properties and can be used to define interactive behaviors, triggers, or custom metadata for game elements.

---

## Files

Tiled works with several file formats:

### PNG
- **Usage:** Commonly used for spritesheets.
- **Note:** Ensure your PNG files have appropriate resolutions and are optimized for performance.

### TMX
- **Usage:** The primary file format for Tiled maps. It stores the arrangement of layers, tiles, and properties.
- **Note:** TMX files are XML-based, making them easy to edit and integrate with various game engines.

### TSX
- **Usage:** Used for tilesets created from spritesheets.
- **Note:** TSX files store metadata for the tiles, such as properties and the path to the associated PNG.

### JSON
- **Usage:** it's also possible to export the map to JSON.
---

## Naming Conventions in Tiled

- **TSX Files:** Name your tileset files clearly, reflecting the content or theme of the spritesheet (e.g., `grassland.tsx`, `buildings.tsx`).

> **To Do:** Further develop naming conventions to include layers, object groups, and tile properties if needed. Consistency in naming will help manage larger projects.
