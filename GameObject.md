**Abstract**

**Implements** `JsonSerializable`

Basic object in the game.

[Example](#example)
## API

Constructor:

`GameObject(GameController game, Config cfg)` DEPRICATED

`GameObject(GameController game)`

Protected Variables: 
| Type | Name | Description |
|------|------|-------------|
| `Graphic` | `texture` | The graphical component of the object |
| `Point` | `point` | The current location of the object (Set with `move()`) |
| `CollisionMask` | `Mask` | The objects collision mask |
| `String` | `name` | Name of the object |
| `GameController` | `parentGame` | Game Controller the object is part of |
| `boolean` | `destroyed` | If the object has been destroyed |
| `Config` | `cfg` | DEPRICATED: use `parentGame.getConfig()` insted. The game's configuration |
| `String` | `tag` | Object tag, used for classifying objects, and for collision layers |

Base Methods: (Do not override these)
| Visibility | Return | Method | Description |
|------------|--------|--------|-------------|
|`public`|`void`|`Init()`| Initializes the object, called by GameController during the init phase |
|`public`|`void`|`setTexture(Graphic x)`| Sets the texture of the object to `x` |
|`public`|`int`|`getX()`| Returns the x position of the object |
|`public`|`int`|`getY()`| Returns the y position of the object |
|`public`|`Point`|`getPoint()`| Returns the position of the object as a `java.awt.Point` |
|`public`|`void`|`setDepth(int Depth)`| Sets the draw depth of the object |
|`public`|`void`|`move(Point p)`| Moves the object `p` from where it was |
|`public`|`void`|`move(int x, int y)`| Moves the object by `x` and `y` in their respective axis |
|`public`|`boolean`|`moveC(Point p, String ignoreTag)` | Moves the object towards `p`, stopping for any collision with objects with out `ignoreTag` |
|`public`|`boolean`|`moveC(Point p)`| Calles `moveC(p, "")` |
|`public`|`boolean`|`moveC(int x, int y)`| Calles `moveC(new Point(x, y), "")` |
|`public`|`boolean`|`moveC(int x, int y, String ignoreTag)`| Calles `moveC(new Point(x, y), ignoreTag)` |
|`public`|`void`|`moveA(int x, int y)`| Moves the object to (`x`, `y`) |
|`public`|`String`|`getName()`| Gets the name of the object |
|`public`|`String`|`getTag()`| Gets the object's tag |
|`public`|`boolean`|`isDestoryed()`| Returns if the object is marked as destroyed |
|`protected`| `boolean`|`checkcollide(GameObject other)`| Checks if the object is colliding with `other` |
|`protected`|`boolean`|`checkcollide(GameObject other, Point p)`| Checks if the object would be colliding with `other` if it was at `p` |
|`public`|`void`|`destroy()`| Marks the object as destroyed |
|`public`|`void`|`setDestroyed(boolean x)`| Sets the object's destroyed state to `x` |
|`public`|`String`|`save()`| Returns a string representation of the object for saving it to a file (For PGS world saving) |
|`protected`|`void`|`setDefParam(String[] file)`| Sets the GameObject variables from a PGS save file |
|`protected`|`void`|`setDefParam(JsonObj obj)`| Sets the GameObject variables from JSON |
|`public`|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON representation of the object |
|`public`|`void`|`deserialize(JsonObj obj)`| Inherited from `JsonSerializable`. Sets the GameObject variables on the object |

Abstract Methods:
| Visibility | Return | Method | Description |
|------------|--------|--------|-------------|
|`protected`|`void`|`setCollisionMask()`| Sets up the collision mask. Called during the init phase |
|`protected`|`void`|`setDraw()`| Sets up the texture. Called during the init phase |
|`public`|`void`|`preInit()`| Called during the preInit phase |
|`public`|`void`|`postInit()`| Called during the postInit phase |
|`public`|`void`|`onTick(InputManeger input)`| Called every tick by GameController while the object is not destoryed. This is when movement should happen, along with user input |
|`public`|`String`|`getType()`| Should return a uniqe type for each class. This type is used during world save/load to initialize object |
|`public`|`GameObject`|`newObj(String[] file)`| For PGS. Returns a new object of the class with all parametrs set from a world save save. Should call `setDefParm(String[])` to set the GameObject variables |
|`public`|`GameObject`|`newObj(JsonObj obj)`| For JSON. Returns a new object of the class with all parametrs set from a world save save. Should call `setDefParm(JsonObj)` to set the GameObject variables |

Methods that can be overridden:
| Visibility | Return | Method | Description |
|------------|--------|--------|-------------|
|`public`|`void`|`onGTick()`| Called by GameController just before rendering. To receive this event you must subscribe with `GameController.addGTick(GameObject)` |
|`protected`|`void`|`collided(GameObject object)`| Called every tick that this object is colliding with another object. Also called from `moveC()` |
|`protected`|`void`|`collideEnter(GameObject object)`| Called on the first tick that this object is colliding with another object |
|`protected`|`void`|`collideExit(GameObject object)`| Called after the last tick that this object is colliding with another object |
|`public`|`void`|`onMouseClicked(int x, int y)`| Called when the user clicks on the game window. To receive this event you must subscribe with `GameController.addMouseUser(GameObject)` |
|`public`|`void`|`deadTick(InputManeger input)`| Similar to `onTick()`, called when the object is marked as destroyed. To receive this event you must subscribe with `GameController.addDeadTick(GameObject)` |
|`protected`|`void`|`onDestory()`| Called when the object is destroyed |
|`protected`|`String`|`onSave()`| For PGS. Called during the save prosses. The returned string should have any class specific variables that need to be saved |
|`protected`|`void`|`onSave(JsonObj obj)`| For JSON. Called during the save prosses. All class specific variables the need to be saved can be added to the JSON object |

## Example
[Top](#)

```java
// You should only import the parts of these packages that you need
// They are only fully imported to reduce the number of lines needed here
import peterGames.*;
import peterGraphics.*;

public class ExampleObject extends GameObject {
    
    // Example of class variable
    protected int moveSpeed = 5;
    
    // Constructor, must take in a GameController. Also takes in the variables for your class
    public ExampleObject(GameController game, int moveSpeed) {
        // Calling super(game) runs the GameObject constructor and sets up all variables from GameObject
        super(game);
        // Set class specific variables
        this.moveSpeed = moveSpeed;
    }
    
    // Sets the collision mask
    @Override
    protected void setCollisionMask(CollisionMask mask) {
        // Adds a 10 unit square centered on the origin to the mask
        mask.addShape(Shape.Rect(-5, -5, 10, 10);
    }
    
    // Sets the texture
    @Override
    protected void setDraw(Graphic texture) {
        // Adds a 10 unit red square centered on the origin to the texture
        texture.rect(-5, -5, 10, 10, 255, 0, 0);
    }
    
    // This example has nothing that needs to be run during the pre or post-init phases
    @Override
    public void preInit() {}
    @Override
    public void postInit() {}
    
    // Called every tick
    @Override
    public void onTick(InputManeger input) {
        Vecotr3D dir = new Vecotr2D();
        
        // The inputs used here are the names from the configuration not the actual key names
        // Checks if the input for up or down were pressed and sets the x component of the dir variable
        if(input.wasKeyPressed("down")) {
            dir.x = 1;
        } else if(input.wasKeyPressed("up")) {
            dir.x = -1;
        }
        
        // Checks if the input for left or right were pressed and sets the y component of the dir variable
        if(input.wasKeyPressed("right")) {
            dir.y = 1;
        } else if(input.wasKeyPressed("left")) {
            dir.y = -1;
        }
        
        // Normalizes the vector (sets the magnitude to 1) so you can not go faster diagonally
        dir.normalize();
        // Scales the vector to the move speed
        dir.scale(moveSpeed);
        // Moves the object with collisions
        moveC(dir.x, dir.y);
    }
    
    @Override
    public String getType() {
        // This does not need to match the name of the class, but must be unique to this class
        return "exampleObject";
    }
    
    // Outdated function
    @Override
    public GameObject newObj(String[] file) {}
    
    // Creates a new ExampleObject from JSON, called during world load
    @Override
    public GameObject newObj(JsonObj obj) {
        // Temporarily holds in a new variable the move speed of the new object
        int ms = 0;
        if(obj.hasKey("moveSpeed")) {
            ms = obj.getKey("moveSpeed").integer();
        }
        // Creates the new object, and passes the move speed
        ExampleObject nO = new ExampleObject(parentGame, ms);
        // Sets all of the GameObject parameters
        nO.setDefParam(obj);
        // Returns the new object to the world controller so that it can be added to the game
        return nO;
    }
    
    // Called when the object is being saved
    @Override
    public void onSave(JsonObj obj) {
        // Adds moveSpeed to the JsonObj so that it is saved
        obj.setKey("moveSpeed", moveSpeed);
    }
}
```
[Top](#)