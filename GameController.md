[Example](#example)

## API

Constructors:
|Constructor| Description |
|-----------|-------------|
|`GameController()`| Creates a new game controller with default parameters named "Game" |
|`GameController(String name)`| Creates a new game controller with default parameters with a custom name |
|`GameController(int fps, int tps, String Name)`| Creates a new game controller setting the fps, tps, and name |
|`GameController(Config x, String Name)`| Creates a new game controller with config and name |

Public Variables:
|Type|Name| Description |
|----|----|-------------|
|[`ErrorLogger`](ErrorLogger)|`eLogger`| Error logger for the game |
|`Point`|`worldSize`| The size of the game world (used by `clampToWorld(Point)`) |
|`Point`|`worldOffset`| The offset from (0,0) of the size of the world (used by `clampToWorld(Point)`) |

Getters and Setters:
|Return|Name| Description |
|------|----|-------------|
|`void`|`setfps(int)`| Sets the desired frames per second |
|`void`|`settps(int)`| Sets the desired ticks per second |
|`void`|`setConfig(Config)`| Sets the current configuration |
|`void`|`setDebugMode(int)`| Sets the debug mode (0: no debug; 1: fps, tps, and time) |
|`String`|`getTime()`| Returns the current time as a formatted string (HH:mm:ss.SSS) |
|`int`|`getfps()`| Returns the desired frames per second |
|`int`|`gettps()`| Returns the desired ticks per second |
|`Config`|`getConfig()`| Returns the current configuration |
|`GameObject[]`|`getObjects()`| Returns an array of all objects in the game |
|`Drawing`|`getDraw()`| Returns the current drawing object |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`void`|`addObject(GameObject)`| Adds a game object to the world |
|`void`|`removeObject(GameObject)`| Removes a game object from the world |
|`boolean`|`colliding(GameObject, Point)`| Checks if the game object is colliding with anything else in the world at the location provided |
|`boolean`|`colliding(GameObject, Point, String)`| Checks if the game object is colliding with anything ekse if the world that does not have the tag, at the location provided |
|`GameObject`|`collidingG(GameObject, Point, String)`| Similar to `colliding(GameObject, Point, String)`, but returns the object it is colliding with |
|`Point`|`clampToScreen(Point)`| Clamps a point to the visible window |
|`void`|`addMouseUser(GameObject)`| Subscribes a game object to mouse events |
|`void`|`removeMouseUser(GameObject)`| Unsubscribes a game object from mouse events |
|`void`|`onMousePressed(int, int)`| Called from the JFrame, can be used to simulate a mouse press |
|`void`|`addDeadTick(GameObject)`| Subscribes a game object to dead tick events |
|`void`|`removeDeadTick(GameObject)`| Unsubscribes a game object from dead tick events |
|`void`|`addGTick(GameObject)`| Subscribes a game object to graphics ticks |
|`void`|`removeGTick(GameObject)`| Unsubscribes a game object from graphics ticks |
|`void`|`errorLog(String, String, int, String)`| Runs `eLogger.logError(String, String, int, String)` |
|`Point`|`clampToWorld(Point)`| Clamp a point to the world defined by `worldSize` and `worldOffset` |
|`void`|`saveWorld(String)`| Save the world to a file. Extension does not need to be included |
|`void`|`loadWorld(String)`| Loads a world from file. Extension does not need to be included |
|`void`|`loadWorld(String[])`| Loads a PGS world from string array |
|`void`|`addDefObj(GameObject)`| Adds a default object to the world controller. Calles [`WorldController.addDefObj(GameObject)`](WorldController) |
|[`GameObject[]`](GameObject)|`getObjectsByTag(String)`| Returns an array of all objects with the tag |
|`void`|`repaint()`| Forces the frame to repaint. USE ONLY IF NESSISARY |
|`void`|`setSaveType(WorldController.SaveType)`| Sets the save type of the world controller |
|`void`|`addDebugText(GText)`| Adds debug text to draw (drawn if debug mode is greater that 1) |
|`void`|`removeDebugText(GText)`| Removes debug text |
|`void`|`addInfoText(GText)`| Adds info text to the screen |
|`void`|`removeInfoText(GText)`| Removes info text from the screen |
|`void`|`stop()`| Stops the game. This is a total stop |
|`void`|`run()`| Starts the game. This runs through the initialization phases then starts the frame and tick timers |

## Example

[Top](#)

This example creates a basic game with a player

```java
// Create a new GameController
GameController game = new GameController();

// Create a new object
GamePlayer player = new GamePlayer(game, 5);
// Add the object to the game so that it will show up
game.addObject(player);
// Moves the object to around the middle of the window
player.moveA(100,100);

// Start the game
game.run();
```