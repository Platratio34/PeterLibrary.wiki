**Extends** [`GameObject`](GameObject)

A basic block for the game world. Draws and has a collision mask

## API

Constructor:

`GameBlock(GameController game, int x, int y, int W, int H, int R, int G, int B)`
- Creates a new block at (x,y) with size (W,H), and colored (R,G,B)

Modified methods:
- `String getType()` Returns `"GameBlock"`

Saves:
- `size` : a 2 element array
- `color` : a 3 element array

## Example

```java
GameController game = new GameController();

//Create a new block at (100,100) that is a purple 10 unit square
GameBlock block = new GameBlock(game, 100, 100, 10, 10, 255, 0, 255);
// Add the block to the game and start the game
game.addObject(block);
game.run();
```