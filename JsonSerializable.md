Interface

Adds 2 functions for serializing and deserializing with JSON

Classes that implement it, should also have a constructor that takes in a JsonObj and deserializes from it.

## API

Methods:

`public JsonObj serialize()`
- Serializes the object to JSON, storing all important parameter

`public void deserialize(JsonObj)`
- Deserializes the object from JSON, loading and setting all important parameters

## Examples


```java
// Example variables
int i1 = 13;
String s1 = "This is a string"

public JsonObj serialize() {
    JsonObj obj = new JsonObj();

    // Add class variables to the JsonObj
    obj.setKey("i1", i1);
    obj.setKey("s1", s1);

    return obj;
}

public void deserialize(JsonObj obj) {
    // Check if the JsonObj has the key, then set the class variable to its value
    if(obj.hasKey("i1")) {
        i1 = obj.getKey("i1").integer();
    }
    // Repeat will all variables
    if(obj.hasKey("s1")) {
        s1 = obj.getKey("s1").string();
    }
}
```