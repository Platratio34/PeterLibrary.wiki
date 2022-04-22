**Extends** `JPanel`

<Description>

[Example](#example)

## API

Constructor:

`Drawing()`
- Creates a new drawing, creating a new `ErrorLogger`, and using the default font

`Drawing(ErorrLogger log, Font font)`
- Creates a new drawing, using the provided logger and font

`Drawing(ErrorLogger log)`
- Creates a new drawing, using the provided logger and default font

`Drawing(Font font)`
- Creates a new drawing, creating a new `ErrorLogger`, and using the provided font

Public Methods:
|Return|Mehtod| Description |
|------|------|-------------|
|`void`|`clear()`| Clears and resets the object |
|`void`|`add(Shape)`| Adds a shape to be drawn |
|`void`|`addGraphic(Graphic)`| Adds a graphic to be drawn |
|`void`|`addGraphic(Graphic,int,int)`| Adds a graphic at a specified location |
|`void`|`paint(java.awt.Graphics)`| Inherited from `JPanel`. Called on frame repaint, draws all graphics |
|`ErrorLogger`|`getLogger()`| Returns the objects Error Logger |
|`Camera`|`getCamera()`| Returns the camera used for drawing |

`Drawing` also has methods that duplicate the `Graphic` for adding shapes without a graphic

## Example
[Top](#)

```java

```
[Top](#)