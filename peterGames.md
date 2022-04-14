A package containing a java game engine

Sub packages:
- [`objects`](https://github.com/Platratio34/PeterLibrary/wiki/peterGame.objects) : Basic objects
- [`util`](https://github.com/Platratio34/PeterLibrary/wiki/peterGame.util) : Config classes
- [`timers`](https://github.com/Platratio34/PeterLibrary/wiki/peterGame.timers) : Timers used for frames and ticks
- [`test`](https://github.com/Platratio34/PeterLibrary/wiki/peterGame.test) : Test game for reference and engine testing

Primary Classes:
- [`GameController`](https://github.com/Platratio34/PeterLibrary/wiki/GameController) : Core of the game, keeps track of objects, and runs frames and ticks
- [`GameObject`](https://github.com/Platratio34/PeterLibrary/wiki/GameObject) : (Abstract) Basic object in the game world, all game objects inherit from it
- [`WorldController`](https://github.com/Platratio34/PeterLibrary/wiki/WorldController) : Deals with saving and loading the game
- [`InputManeger`](https://github.com/Platratio34/PeterLibrary/wiki/InputManeger) : Handles input, and provides the data in a user friendly way
- [`CollisionMask`](https://github.com/Platratio34/PeterLibrary/wiki/CollisionMask) : Collision mask for game objects