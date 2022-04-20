Java representation of a JSON object

[Examples](#examples)

## API
Constructor:

`JsonObj()`
- Blank constructor

`JsonObj(Object)`
- New JsonObj with a value

`JsonObj(JsonObj[])`
- New JsonObj with array

`JsonObj(ArrayList<JsonObj>)`
- New JsonObj with array

`JsonObj(String, boolean)`
- New JsonObj for String Parser

Public Methiods:
|Return|Name| Description |
|------|----|-------------|
|`void`|`clear()`| Clears the value, keys and array |
|`boolean`|`load(File)`| Loads from a Java file |
|`boolean`|`load(String)`| Loads from a string |
|`String`|`toString()`| Returns a JSON string, use for saving |
|`String`|`toString(int, boolean)`| Returns a JSON string, with a specified number of indenteds, and compact mode switch |
|`String`|`toStringC()`| Returns a compact JSON string |
|`void`|`setKey(String, Object)`| Adds or sets a key. If the Object implements `JsonSerializable`, it will serialize it |
|`void`|`setValue(Object)`| Sets the value of the object. Sets literal (no quotes) mode as appropriate |
|`void`|`addArray(JsonObj)`| Adds a JsonObj to the array |
|`void`|`addArray(Object)`| Adds an object to the array, serializing as possible |
|`void`|`setC(boolean)`| Sets compact mode (no extra white space) |
|`boolean`|`hasKey(String)`| Returns if the object has the key |
|`JsonObj`|`getKey(String)`| Returns the value of a key |
|`JsonObj`|`arr(int)`| Returns the value at index in the array |
|`JsonObj[]`|`getArr()`| Returns the object array |
|`String`|`string()`| Returns the value as a string. Also converts all escaped characters back to what they are supposed to be |
|`int`|`integer()`| Returns the value as an integer |
|`float`|`floating()`| Returns the value as a float |
|`long`|`longInt()`| Returns the value as a long |
|`double`|`doubleP()`| Returns the value as a double |
|`boolean`|`bool()`| Returns the value as a boolean |
|`void`|`add(String)`| Used by StringParser |

Static Methods:
|Return|Name| Description |
|------|----|-------------|
|`JsonObj`|`parseP(String)`| Parses a file by path, and returns a new JSON object |
|`JsonObj`|`parseD(String)`| Parses a string, and returns a new JSON object |
|`JsonObj`|`parseD(String[])`| Parses a string line array, and returns a new JSON object |

## Examples
[Top](#)

Creating a JsonObj and adding some key value pairs, then prints out the JSON
```java
// Create a new JsonObj
JsonObj obj = new JsonObj();
// Add a numerical value with key "key1"
obj.setKey("key1", 31);
// Add a string value with key "key2"
obj.setKey("key2", "This Is a key");
// Add an array with key "key3", and content [1,2]
obj.setKey("key3", new Object[] {1, 2});
// Print to standard out the JSON. toStringC() can be used to get compact JSON (no extra whitespaces)
System.out.println(obj.toString());
```
Outputs:
```
{
    "key1": 31,
    "key2": "This Is a key",
    "key3": [
        1,
        2
    ]
}
```
Inverse example:
```java
// Create a new JsonObj by parsing a JSON string
JsonObj obj = JsonObj.parseD("{\"key1\":31,\"key2\":\"This Is a key\",\"key3\":[1,2]}");
// Prints out the value of key "key1", witch should be numerical
System.out.println(obj.getKey("key1").integer() + 1);
// Prints out the value of key "key2", witch should be string
System.out.println(obj.getKey("key2").string());
// Prints out element 2 of the array keyed "key3", witch should be numerical
System.out.println(obj.getKey("key3").arr(1).integer() + 1);
```
Outputs:
```
32
This Is a key
3
```

[Top](#)