**Implements** `JsonSerializable`

A Shape for drawing

[Example](#example)

## API

Constructor:

`Shape()`
- Blank constructor

`Shape(int x, int y, int w, int h, int[] pxI, int pyI, Color color, ShapeE shape, String text)`
- Fully parametrized constructor

`Shape(JsonObj obj)`
- Creates a Shape from JSON

Public Variables:
|Type|Name| Description |
|----|----|-------------|
|`int`|`xA`| The x location of the shape |
|`int`|`yA`| The y location of the shape |
|`int`|`wA`| The width of the shape |
|`int`|`hA`| The width of the shape |
|`int[]`|`px`| The array of x coordinate for polygons |
|`int[]`|`py`| The array of y coordinate for polygons |
|`Color`|`colorA`| The color of the shape |
|`ShapeE`|`shapeA`| The shape of the shape |
|`String`|`textA`| The text of the shape |
|`Font`|`fontA`| The font of the text |

Public Methods:
|Return|Mehtod| Description |
|------|------|-------------|
|`void`|`newShape(ShapeE, int, int, int, int, int, int, int)`| Sets the shape, position, size, and color, in that order |
|`void`|`newPolygon(int[], int[], int, int, int)`| Sets shape to `POLYGON`, and sets the point arrays and color |
|`void`|`newPolygonF(int[], int[], int, int, int)`| Sets shape to `POLYGONF`, and sets the point arrays and color |
|`void`|`newText(int, int, String, int, int, int, Font)`| Sets shape to `TEXT`, and sets the position, text, color, and font |
|`void`|`clear()`| Clears and resets the shape |
|`Shape`|`offset(int,int)`| Returns a new shape offset by the amount |
|`void`|`draw(Graphics, int, int, Camera)`| Called by `Drawing` through `Graphic` |
|`Shape`|`copy()`| Returns a copy of this shape |
|`void`|`update()`| Update method for updating shapes, called by `Drawing` |
|`LineSegment[]`|`getLines()`| Returns an array of line segments that make up the outside of the shape |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON representation of the shape |
|`void`|`deserialzie()`| Inherited from `JsonSerializable`. Sets the shape from JSON |

Static Methods:
|Return|Mehtod| Description |
|------|------|-------------|
|`Shape`|`Rect(int,int,int,int)`| Creates and returns a new rectangular shape at position and with size, colored black |
|`Shape`|`Rect(int,int,int,int,Color)`| Creates and returns a new rectangular shape at position and with size, and color |
|`Shape`|`RectF(int,int,int,int,Color)`| Creates and returns a new filled rectangular shape at position and with size, and color |

## Example
[Top](#)

```java

```
[Top](#)