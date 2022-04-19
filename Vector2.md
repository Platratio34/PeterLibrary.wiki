**Implements** `JsonSerializable`

[Example](#example)

## API

Constructors:

`Vector2()`
- Creates a new cector [0,0]

`Vector2(int xi, int yi)`
- Creates a new cector [xi,yi]

`Vector2(Point p)`
- Creates a new vector [p.x,p.y]

`Vector2(JsonObj obj)`
- Creates a new vector from JSON

Public Static Variables:
|Type|Name| Description |
|----|----|-------------|
|`Vector2`|`one`| Vector [1,1] |

Public Varietals:
|Type|Name| Description |
|----|----|-------------|
|`int`|`x`| X component of the vector |
|`int`|`y`| Y component of the vector |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Vector2`|`add(Vector2)`| Returns a new vector that is the sum of this and another vector |
|`Vector2`|`subtract(Vector2)`| Returns a new vector that is the difference of this and another vector |
|`Vector2`|`scale(float)`| Returns a new vector that is this vector multiplied by an amount |
|`double`|`magnitude()`| Returns the magnitude of the vector |
|`JsonObj`|`save()`| DEPRECATED Returns a JsonObj representing the vector |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON object representing the vector |
|`void`|`deserialize()`| Inherited from `JsonSerializable`. Loads the vector from a JSON object |
|`String`|`toSring()`| Returns a nice textural representation of the vector |

## Example
[TOP](#)

WIP