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
|[`ErrorLogger`](https://github.com/Platratio34/PeterLibrary/wiki/ErrorLogger)|`eLogger`| Error logger for the game |
|`Point`|`worldSize`| The size of the game world (used by `clampToWorld(Point)`) |
|`Point`|`worldOffset`| The offset from (0,0) of the size of the world (used by `clampToWorld(Point)`) |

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
|`void`|`addDefObj(GameObject)`| Adds a default object to the world controller. Calles [`WorldController.addDefObj(GameObject)`](https://github.com/Platratio34/PeterLibrary/wiki/WorldController) |
|[`GameObject[]`](https://github.com/Platratio34/PeterLibrary/wiki/GameObject)|`getObjectsByTag(String)`| Returns an array of all objects with the tag |
|`void`|`repaint()`| Forces the frame to repaint. USE ONLY IF NESSISARY |
|`void`|`setSaveType(WorldController.SaveType)`| Sets the save type of the world controller |