**Extends** [`GameObject`](GameObject)

A basic player. Is controlled by the inputs "up", "down", "left", and "right"

## API

Constructor:

`GamePlayer(GameController game, int speed)`
- Creates a new player with speed

Modified methods:
- `String getType()` Returns `"GamePlayer"`

Saves:
- `speed` : an integer

## Example

```java
GameController game = new GameController();

// Create a new player with a speed of 5 units per tick
GamePlayer player = new GamePlayer(game, 5);
// Move the player to (100,100)
player.moveA(100,100)

// Add the player to the game and start the game
game.addObject(player);
game.run();
```