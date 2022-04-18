**Implements** `JsonSerializable`

Constructors:

`Config()`
- Creates a new configuration with fps, tps, width, and hight, at 1, and debug at 0

`Config(int Fps, int Tps, List<Key> keys, int Width, int Hight, int Debug)`
- Creates a new configuration with custom values

`Config(JsonObj obj)`
- Creates a new configuration from JSON

Public Variables:
|Type|Name| Description |
|----|----|-------------|
|`int`|`fps`| Frames per second |
|`int`|`tps`| Logical ticks per second |
|`HashMap<String, Key>`|`keys`| Key associations |
|`int`|`width`| The width of the game window |
|`int`|`hight`| The hight of the game window |
|`int`|`debug`| The debug mode of the game |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Config`|`copy()`| Returns a new Config that is a copy of this config. The keys map is duplicated |
|`String`|`print()`| Creates a string representation of the configuration for printing |
|`void`|`load(String)`| Loads the configuration from the `print()` string |
|`void`|`addKey(int, String, int)`| Adds a key to the list. Creates a new key using `Key(int, String, int)`. The first int is the internal ID, and the second is the external (Java) ID |
|`void`|`addKey(Key)`| Adds a key to the list |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Creates a JSON object representing the configuration |
|`void`|`deserialize(JsonObj)`| Inherited from `JsonSerializable`. Loads the configuration from JSON |

[Top](#)