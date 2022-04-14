**Implements** `JsonSerializable`

Constructors:

`Key(int ID, String Name, int Key)`
- Creates a new Key with internal id, name, and external (Java) id

`Key(JsonObj obj)`
- Creates a new Key from JSON

Public Variables
|Type|Name| Description |
|----|----|-------------|
|`int`|`id`| Internal ID of the key |
|`String`|`name`| Descriptive name of the use of the key |
|`int`|`key`| External (Java) ID of the key |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Key`|`clone()`| Returns an exact copy of the key |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Creates a JSON object the represents the key association |
|`void`|`deserialize()`| Inherited from `JsonSerializable`. Loads the key association from JSON |