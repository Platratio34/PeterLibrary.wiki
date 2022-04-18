Implements `KeyListener`

Handles keyboard input.

Constructor:

`InputManeger(List<Key> Keys)`

Keys is a `List<Key>` containing key assignments for the manager

Public Methods:
|Return|Mehtod| Description |
|------|------|-------------|
|`void`|`setKeys(List<Key>)`| Sets the the key list |
|`void`|`reset()`| Resets and clears all key assignments |
|`void`|`keyPressed(KeyEvent)`| Called from a key listener |
|`void`|`keyPressed(int)`| Simulates a key press by external id |
|`void`|`keyReleased(KeyEvent)`| Called from a key listener |
|`void`|`keyReleased(int)`| Simulates a key release by external id |
|`void`|`keyTyped(KeyEvent)`| Called from a key listener |
|`void`|`keyTyped(int)`| Simulates a key type by external id |
|`boolean`|`wasKeyPressed(int)`| Checks if a key was pressed by external id |
|`boolean`|`wasKeyPressedI(int)`| Checks if a key was pressed by internal id |
|`boolean`|`wasKeyPressed(String)`| Checks if a key was pressed by name |
|`boolean`|`wasKeyReleased(int)`| Checks if a key was released by external id |
|`boolean`|`wasKeyReleasedI(int)`| Checks if a key was released by internal id |
|`boolean`|`wasKeyReleased(String)`| Checks if a key was released by name |
|`boolean`|`wasKeyTyped(int)`| Checks if a key was typed by external id |
|`boolean`|`wasKeyTypedI(int)`| Checks if a key was typed by internal id |
|`boolean`|`wasKeyTyped(String)`| Checks if a key was typed by name |

[Top](#)