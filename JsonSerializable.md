Interface

Adds 2 functions for serializing and deserializing with JSON

Classes that implement it, should also have a constructor that takes in a JsonObj and deserializes from it.

Methods:

`public JsonObj serialize()`
- Serializes the object to JSON, storing all important parameter

`public void deserialize(JsonObj)`
- Deserializes the object from JSON, loading and setting all important parameters