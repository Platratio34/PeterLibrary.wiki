**Extends** [`GameObject`](GameObject)

Graphical text that appears at a location in the game world.

## API

Constructors:

`GameText(GameController game, String Name)`
- Creates a new game text with text, using the default font (12pt. Monospaced plain)

`GameText(GameController game, String Name, Font font_)`
- Creates a new game text with text and font

Modified methods:
- `String getType()` Returns `"GameText"`

New Methdos:
- `void setText(String)` : Sets the displayed text
- `void setText(String,Font)` : Set the displayed text and font

Saves:
- `font` : a 3 element array: [name, style, size]

## Example

```java
GameController game = new GameController();

// Create a new game text with the text "This Is A Test Of Text"
GameText text = new GameText(game, "This Is A Test Of Text");
// Move the text to (100,100)
text.moveA(100,100)

// Add the text to the game and start the game
game.addObject(text);
game.run();
```