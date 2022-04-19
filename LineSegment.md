**Implements** `JsonSerializable`

[Example](#example)

## API

Constructors:
`LineSegment(double x1, double y1, double x2, double y2)`
- Creates a new line from (x1,y1) to (x2,y2)

`LineSegment(Vector2D point1, Vector2D point2)`
- Creates a new line from point1 to point2

`LineSegment(JsonObj obj)`
- Creates a new line from JSON

Public Methods:
|Return|Name| Description |
|------|----|-------------|
|`Vector2D`|`getP1()`| Returns a new vector representing point 1 of the line |
|`Vector2D`|`getP2()`| Returns a new vector representing point 2 of the line |
|`double`|`getM()`| Returns the slope of the line |
|`double`|`getB()`| Returns the y-intercept of the line |
|`void`|`setP1(Vector2D)`| Sets point 1 to the vector |
|`void`|`setP2(Vector2D)`| Sets point 2 to the vector |
|`boolean`|`isOnLine(double, double)`| Checks if the point is on the line |
|`boolean`|`colliding(LineSegment)`| Checks if the 2 lines collide |
|`LineSegment`|`clone()`| Returns a clone of the line segment |
|`LineSegment`|`offset(int,int)`| Returns a new LineSegment offset by an amount |
|`JsonObj`|`serialize()`| Inherited from `JsonSerializable`. Returns a JSON representation of the line segment |
|`void`|`deserialize(JsonObj)`| Inherited from `JsonSerializable`. Loads the line segment from JSON |

## Example
[Top](#)

WIP