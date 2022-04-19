**Implements** `JsonSerializable`

[Example](#example)

## API

Constructors:

`Vector3D()`
- Creates a new vector [0,0,0]

`Vector3D(double xi, double yi, double zi)`
- Creates a new vector [xi,yi,zi]

`Vector3(JsonObj obj)`
- Creates a new vector from JSON

Public Static Variables:
|Type|Name| Description |
|----|----|-------------|
|`Vector3D`|`one`| Vector [1,1,1] |

Public Varietals:
|Type|Name| Description |
|----|----|-------------|
|`double`|`x`| X component of the vector |
|`double`|`y`| Y component of the vector |
|`double`|`Z`| Z component of the vector |

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Vector3D`|`add(Vector3D)`| Returns a new vector that is the sum of this and another vector |
|`Vector3D`|`subtract(Vector3D)`| Returns a new vector that is the difference of this and another vector |
|`Vector3D`|`scale(float)`| Returns a new vector that is this vector multiplied by an amount |
|`double`|`magnitude()`| Returns the magnitude of the vector |
|`void`|`normalize()`| Normalizes the vector (sets the magnitude to 1) |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON object representing the vector |
|`void`|`deserialize()`| Inherited from `JsonSerializable`. Loads the vector from a JSON object |
|`String`|`toSring()`| Returns a nice textural representation of the vector |

## Example
[TOP](#)

WIP