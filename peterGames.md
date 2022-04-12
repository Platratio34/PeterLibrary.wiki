A package containing a java game engine

Sub packages:
- objects : Basic objects
- util : Config classes
- timers : Timers used for frames and ticks
- test : Test game for reference and engine testing

Primary Classes:
- GameController : Core of the game, keeps track of objects, and runs frames and ticks
- GameObject : (Abstract) Basic object in the game world, all game objects inherit from it
- WorldController : Deals with saving and loading the game
- InputManeger : Handles input, and provides the data in a user friendly way
- CollisionMask : Collision mask for GameObjects