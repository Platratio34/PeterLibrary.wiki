**Implements** `JsonSerializable`

[Example](#example)

## API

Constructors:

`Vector2D()`
- Creates a new vector [0,0]

`Vector2D(double xi, double yi)`
- Creates a new vector [xi,yi]

`Vector2D(JsonObj obj)`
- Creates a new vector from JSON

Public Static Variables:
|Type|Name| Description |
|----|----|-------------|
|`Vector2D`|`one`| Vector [1,1] |

Public Varietals:
|Type|Name| Description |
|----|----|-------------|
|`double`|`x`| X component of the vector |
|`double`|`y`| Y component of the vector |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Vector2D`|`add(Vector2D)`| Returns a new vector that is the sum of this and another vector |
|`Vector2D`|`subtract(Vector2D)`| Returns a new vector that is the difference of this and another vector |
|`Vector2D`|`scale(double)`| Returns a new vector that is this vector multiplied by an amount |
|`Vector2`|`scaleI(fload)`| Returns a new integer vector that is this vector scaled by an amount |
|`double`|`magnitude()`| Returns the magnitude of the vector |
|`void`|`normalize()`| Normalizes this vector (sets the magnitude to 1) |
|`Vector2D`|`copy()`| Returns a copy of this vector |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON object representing the vector |
|`void`|`deserialize()`| Inherited from `JsonSerializable`. Loads the vector from a JSON object |
|`String`|`toSring()`| Returns a nice textural representation of the vector |

## Example
[TOP](#)

WIP