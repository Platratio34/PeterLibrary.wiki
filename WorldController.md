Constructor:

`WorldController(GameController)`

Creates a new world controller connected to a game controller

Public Varibles:
|Type|Name| Description |
|----|----|-------------|
|`SaveType`|saveType| The save method to use. Current options are `SaveType.PGS` and `SaveType.JSON` |

Public Methods:
|Return|Method| Description |
|------|------|-------------|
|`void`|`loadDefault()`| Loads the default world. For PGS: default.txt, and for JSON: default.json |
|`void`|`loadWorld(String[])`| Loads a PGS world file |
|`void`|`loadWorld(String)`| Loads a world file by filename. Uses filename extension to determine witch method to load with |
|`void`|`loadChunk(int, int)`| Not yet implemented |
|`void`|`saveChunk(int, int)`| Not yet implemented |
|`void`|`saveWorld(String, GameObject[])`| Saves a world to a file by filename. Uses filename extension to determine witch method to save with, will add extension based on `saveType` |
|`void`|`addDefObj(GameObject)`| Adds a game object to be used when loading the world. All custom game objects should be added so that they can be properly created on world load |

Public Enum: `SaveType`
|Value| Description |
|----|-------------|
|`PGS`| Peter Game Save. Saved in a propriety method, with the extension .txt |
|`JSON`| JSON - JavaScript Object Notation. Saves using JSON, with the extension .json |