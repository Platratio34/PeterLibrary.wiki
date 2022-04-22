**Implements** `JsonSerializable`

A graphic. Collection of shapes used for drawing.

[Example](#example)

## API

Constructor:

`Graphic()`
- Default constructor

`Graphic(Shapes[])`
- Creates a new graphic from an array of shapes

`Graphic(JsonObj)`
- Creates a new graphic from JSON

Public Methods:
|Return|Mehtod| Description |
|------|------|-------------|
|`void`|`clear()`| Clears and resets the graphic |
|`void`|`setPoint(Point)`| Sets the location of the graphic |
|`void`|`setDraw(boolean)`| Sets the visibility of the graphic |
|`void`|`draw(Graphics,ErrorLogger,Camera)`| Draws the graphic. Called from `Drawing.paint()` |
|`void`|`setDepth(int)`| Sets the draw depth of the graphic. Higher draw depth is on top |
|`int`|`getDepth()`| Returns the draw depth |
|`JsonObj`|`serializ()`| Inherited from `JsonSerializable`. Creates a JSON representation of the graphic |
|`void`|`deserializ(JsonObj)`| Inherited from `JsonSerializable`. Sets the shapes from JSON |
|`void`|`rect(int, int, int, int, int, int, int)`| Creates a new rectangle with location, size, and color |
|`void`|`line(int, int, int, int, int, int, int)`| Creates a new line by point 1, point 2, and color |
|`void`|`circle(int, int, int, int, int, int, int)`| Creates a new circle with location, size, and color |
|`void`|`polygon(int, int, int, int, int, int, int, int, int)`| Creates a new 3 point polygon with 3 points, and color |
|`void`|`polygon(int, int, int, int, int, int, int, int, int, int, int)`| Creates a new 4 point polygon with 4 points, and color |
|`void`|`polygon(int[], int[], int, int, int)`| Creates a new polygon with points, and color |
|`void`|`rectF(int, int, int, int, int, int, int)`| Creates a new filled rectangle with location, size, and color |
|`void`|`lineF(int, int, int, int, int, int, int)`| Creates a new filled line by point 1, point 2, and color |
|`void`|`circleF(int, int, int, int, int, int, int)`| Creates a new filled circle with location, size, and color |
|`void`|`polygonF(int, int, int, int, int, int, int, int, int)`| Creates a new filled 3 point polygon with 3 points, and color |
|`void`|`polygonF(int, int, int, int, int, int, int, int, int, int, int)`| Creates a new filled 4 point polygon with 4 points, and color |
|`void`|`polygonF(int[], int[], int, int, int)`| Creates a new filled polygon with points, and color |
|`void`|`text(int, int, char, int, int, int)`| Creates text at location, text, and color |
|`void`|`text(int, int, String, int, int, int)`| Creates text at location, text, and color |
|`void`|`text(int, int, char, int, int, int, Font)`| Creates text at location, text, color, and font |
|`void`|`text(int, int, String, int, int, int, Font)`| Creates text at location, text, color, and font |

Overidable methods:

`protected void onDraw(Graphics g, ErrorLogger eLogger, Camera camera)`
- For custom graphics, called be drawing shapes.

## Example
[Top](#)

```java

```
[Top](#)