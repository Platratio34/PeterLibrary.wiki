**Implements** `JsonSerializable`

[Example](#example)

## API

Constructors:

`Vector3()`
- Creates a new vector [0,0,0]

`Vector3(int xi, int yi)`
- Creates a new vector [xi,yi,zi]

`Vector3(JsonObj obj)`
- Creates a new vector from JSON

Public Static Variables:
|Type|Name| Description |
|----|----|-------------|
|`Vector3`|`one`| Vector [1,1,1] |

Public Varietals:
|Type|Name| Description |
|----|----|-------------|
|`int`|`x`| X component of the vector |
|`int`|`y`| Y component of the vector |
|`int`|`Z`| Z component of the vector |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Vector3`|`add(Vector3)`| Returns a new vector that is the sum of this and another vector |
|`Vector3`|`subtract(Vector3)`| Returns a new vector that is the difference of this and another vector |
|`Vector3`|`scale(float)`| Returns a new vector that is this vector multiplied by an amount |
|`double`|`magnitude()`| Returns the magnitude of the vector |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON object representing the vector |
|`void`|`deserialize()`| Inherited from `JsonSerializable`. Loads the vector from a JSON object |
|`String`|`toSring()`| Returns a nice textural representation of the vector |

## Example
[TOP](#)

WIP