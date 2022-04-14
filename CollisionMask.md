Holds a mask for collision detection, and the functions to check for collision

Constructor:

`CollisionMask()`

Public Methods:
|Retrun|Method| Description |
|------|------|-------------|
|`LineSegment[]`|`getLines()`| Returns the line segments that make up the mask |
|`void`|`setLines(LineSegment[])`| Sets the line segments that make up the mask |
|`void`|`addLines(LineSegment[])`| Adds lines to the array |
|`Graphic`|`getGraphic()`| Gets a debug graphic of the line segments |
|`void`|`addLine(LineSegment)`| Adds a line segment |
|`void`|`addShape(Shape)`| Adds line segments from a shape |
|`void`|`reset()`| Resets and removes all line segments |
|`boolean`|`checkCollide(CollisionMask, Point, Point)`| Checks if this mask is colliding with another. The first point is the location of this mask, and the second point is the location of the other mask |
|`boolean`|`checkCollide(LineSegment, Point)`| Checks if the line segment is colliding with this mask. The point is the location of this mask |
|`boolean`|`checkInside(Point, Point)`| Checks if the fist point is inside the mask. The second point is the location of this mask |
|`String`|`save()`| Returns `"null; no saving yet\n"` |