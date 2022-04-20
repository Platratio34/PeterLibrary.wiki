**Abstract**

**Extends** [`GameObject`](GameObject)

Graphical text that appears at a location in the game world.

[Example](#example)

## API

Constructors:

`GameButton(GameController game, String Name, int W, int H)`
- Creates a new button with name, and size (W,H)

`GameButton(GameController game, String Name, int x, int y, int W, int H)`
- Creates a new button at (x,y), with name, and size (W,H)

Modified methods:
- `String getType()` Returns `"Game Button"`

New Methdos:
- `boolean isPressed()` : Returns the current state of the button
- `void setPressed(boolean)` : Set the current state of the button
- `boolean nextPress()` : Waits for the next press of the button, then returns the new state. WARNING: this will tie up the thread until the button is pressed

Abstract Methods:
- `protected abstract void onPressed(boolean Pressed)` : Called when the button is pressed, and passes the current state of the button

Saves:
- `size` : a 2 element array: [w,h]
- `pres` : a boolean

## Example

[Top](#)

```java
GameController game = new GameController();

// Create a new button with the name "This Is A Test Of Text", at (100,100) and sized (150,15) and defines the abstract method
GameButton button = new GameButton (game, "This is a button", 100, 100, 150, 15) {
    // Define the abstract method onPressed(booelan)
    @Override
    protected void onPressde(boolean p) {
        // Every time the button is pressed, print to the standard out some text plus the current state of the button
        System.out.println("I was Pressed! " + p);
    }
}

// Add the button to the game and start the game
game.addObject(button);
game.run();
```