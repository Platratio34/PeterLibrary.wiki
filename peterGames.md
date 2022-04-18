A package containing a java game engine

Sub packages:
- [`objects`](peterGame.objects) : Basic objects
- [`util`](peterGame.util) : Config classes
- [`timers`](peterGame.timers) : Timers used for frames and ticks
- [`test`](peterGame.test) : Test game for reference and engine testing

Primary Classes:
- [`GameController`](GameController) : Core of the game, keeps track of objects, and runs frames and ticks
- [`GameObject`](GameObject) : (Abstract) Basic object in the game world, all game objects inherit from it
- [`WorldController`](WorldController) : Deals with saving and loading the game
- [`InputManeger`](InputManeger) : Handles input, and provides the data in a user friendly way
- [`CollisionMask`](CollisionMask) : Collision mask for game objects