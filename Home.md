# Frontier WIKI

1. Libgdx general Concepts
2. Libgdx Demo Example


## Libgdx general Concepts

This text will shortly try to explain the core concepts used by our application. For more Information refer to the official [Documentation](https://libgdx.com/wiki/)

In this Overcview the following topics will elaborated on:

1. [Modules](#Modules)
2. [Application Life Cycle](#application-life-cycle)
3. [ViewPorts](#viewports)
4. [Loading Assets](#loading-assets)
5. [Rendering](#rendering)
6. [Enitity Framework Ashley](#enitity-framework-ashley)
7. [Input Handling](#input-handling)
8. [User Interfaces](#user-interfaces)
9. [Others (Audio, Physics, Texture Packing, Tile Maps, Saving)](#others-audio-physics-texture-packing-tile-maps-saving)



### Modules
> https://libgdx.com/wiki/app/the-application-framework

**Application:** runs the application and informs an API client about application level events, such as window resizing. Provides logging facilities and querying methods, e.g., memory usage.

**Files:** exposes the underlying file system(s) of the platform. Provides an abstraction over different types of file locations on top of a custom file handle system (which does not inter-operate with Java’s File class).

**Input:** informs the API client of user input such as mouse, keyboard, touch or accelerometer events. Both polling and event driven processing are supported.

**Net:** provides means to access resources via HTTP/HTTPS in a cross-platform way, as well as create TCP server and client sockets.

**Audio:** provides means to playback sound effects and streaming music as well as directly accessing audio devices for PCM audio input/output.

**Graphics:** exposes OpenGL ES 2.0 (where available) and allows querying/setting video modes and similar things.

### Application Life Cycle
    
> [Documentation](https://libgdx.com/wiki/app/the-life-cycle#applicationlistener)

The base structure of every libgdx application. 

```java
public class SomeLevel extends ApplicationAdapter {

    @Override
    public void create() {
        //init & load assets
    }

    @Override
    public void render() {
        //Method called by the game loop from the application every time rendering should be performed.
    }

    @Override
    public void dispose() {
        //unload assets
    }
}
```

### Viewports

> [Documentation](https://libgdx.com/wiki/graphics/viewports)

[Click here for interactive example](https://raeleus.github.io/viewports-sample-project/)

Viewports define how your rendered graphics behave to the screen size and ratio. They also handle 
the projection from user input (e.g. user clicks with the mouse) to the in game coordinates ([This is handled by the camera, in our 2d case this is the "OrthographicCamera"](https://libgdx.com/wiki/graphics/2d/orthographic-camera)).

Multiple Viewports can be used at the same time, in our case will be probably using 2 Viewports. One handles the Interaction, rendering and projection with the ingame world the other with the ui.


Here an example where the extended Viewport displays 8m by 8m ingame area to the screen and the screenviewport is holding the ui.

```java 
        // create view with world coordinates
        extendedViewport = new ExtendViewport(8, 8);
        extendedViewport.getCamera().position.set(8, 4, 0);

        // create ui
        screenViewport = new ScreenViewport();
        stage = new Stage(screenViewport, batch);
        gameUi = new GameUi(stage);
```

### Loading Assets

#### Creating assets

There are 2 important methods of packing/creating assets which we will be using 

1. [Skin composer](https://libgdx.com/wiki/tools/skin-composer), used for creating ui (like css for html).
2. [Texture Packer](https://libgdx.com/wiki/tools/texture-packer), a gradle task (also as ui editor available) that packs all textures in one big texture. This enbles not having to load them seperatly.


![Texture atlas example](./atlas.png)

> Example of a texture atlas

#### Loading Assets

The loading of assets is managed with the [AssetManager](https://libgdx.com/wiki/managing-your-assets)

It supports many different assets types: https://libgdx.com/wiki/managing-your-assets#adding-assets-to-the-queue


and enables to not having to dispose them individually but instead having just to dispose the manager.

```java
manager.dispose();
```

### Rendering

> [Documentation](https://libgdx.com/wiki/graphics/2d/spritebatch-textureregions-and-sprites)

With the spritebatch sprites/images can be drawn as one batch.

```java
private Sprite sprite;
...
Texture texture = new Texture(Gdx.files.internal("image.png"));
sprite = new Sprite(texture, 20, 20, 50, 50);
sprite.setPosition(10, 10);
sprite.setRotation(45);
...
batch.begin();
sprite.draw(batch);
batch.end();
```

### Entity Framework Ashley

Inheritance in object oriented languages is not optimal for structuring game logic and performance. This is why in 
Game Development an ECS (Entity Component System) is used. In our case this is The [Ashley Entity Framework](https://github.com/libgdx/ashley).


![ECS](./ECS_Simple_Layout.png)

With ECS, you break down the game objects into three parts:

- Entity: A unique ID representing an object.
- Component: Data containers that hold specific attributes (e.g., position, velocity).
- System: Logic that processes entities with certain components.


#### Example: Movement System

**Components:**

- Position: Holds x and y coordinates.
- Velocity: Holds movement speed in x and y directions.

**Entity:**

- Simply a container to hold components (e.g., a player entity might have both a Position and a Velocity component).

**System:**

MovementSystem:

Iterates over entities that have both Position and Velocity components and updates their positions based on the velocity.


The ashley entity framwork is described here: https://github.com/libgdx/ashley/wiki/How-to-use-Ashley

If this is not enough there are some youtube videos explaining the concept further:

- [Short explanation](https://youtu.be/2rW7ALyHaas?si=94hadJ8_g8J6Z074)
- [Long Explanation](https://youtu.be/Z-CILn2w9K0?si=m7ofV8KCcHOtkVpI&t=349)

### Input Handling

Input can be handled by listeners(Creating a listnener for input events) or polling(checking every frame).


#### Event handling

> [Documentation](https://libgdx.com/wiki/input/event-handling)

```java
Gdx.input.setInputProcessor(new InputAdapter () {
   @Override
   public boolean touchDown (int x, int y, int pointer, int button) {
      // your touch down code here
      return true; // return true to indicate the event was handled
   }

   @Override
   public boolean touchUp (int x, int y, int pointer, int button) {
      // your touch up code here
      return true; // return true to indicate the event was handled
   }
});
```

Multiple of these can listen to user input:

```java
InputMultiplexer multiplexer = new InputMultiplexer();
multiplexer.addProcessor(new MyUiInputProcessor());
multiplexer.addProcessor(new MyGameInputProcessor());
Gdx.input.setInputProcessor(multiplexer);
```

#### Polling

> [Documentation](https://libgdx.com/wiki/input/polling)

```java
boolean isAPressed = Gdx.input.isKeyPressed(Keys.A);
```

### User Interfaces

> [Documentation](https://libgdx.com/wiki/graphics/2d/scene2d/scene2d-ui)

User interfaces are done similarly to javafx when you add them in code. Ui styling can be done with skins [Explained in Loading Assets](#loading-assets)

### Others (Animation, Tile Maps, Saving)

#### Animation

> [Documentation](https://libgdx.com/wiki/graphics/2d/2d-animation)

Animation can also be loaded in a texture atlas with the texture manager.


#### Tile Maps

> [Documentation](https://libgdx.com/wiki/graphics/2d/tile-maps)


Libgdx supports loading tilemaps which enables level designing or generating levels. For this a [tileset](https://itch.io/game-assets/tag-tileset) is needed. 

For designing tile maps this editor is often used: https://www.mapeditor.org/



#### Saving

This can be done by converting entities and game state to json and saving it to the disk.
