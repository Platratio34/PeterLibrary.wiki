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

Overidable methods:

`protected void onDraw(Graphics g, ErrorLogger eLogger, Camera camera)`
- For custom graphics, called be drawing shapes.

## Example
[Top](#)

```java

```
[Top](#)