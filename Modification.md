## Adding a new modification item.
Use this code:
* `new Modification(string itemName, string originalItemName);`

Example:
* `Modification mod = new Modification("New brick", "Brick");` - Use this variable for the next functions.

**Please note: you must create a new modification in the Main method.**

## Loading custom files.
To load **sprites**/**textures**/**sounds** you have to use a special methods:
* `mod.LoadSprite(string Path, int PixelsPerUnit, Filter filterMode);`
* `mod.LoadTexture(string Path, Filter filterMode);`
* `mod.LoadSound(string Path);`

Example:
* `Sprite sprite = Modification.LoadSprite("TestSprite.png", 10, FilterMode.Point);`

## Spawning a new physical object.
Use this code:
* `mod.CreatePhysicalObject(string name, Sprite sprite);`

This function returns the GameObject.

Example:
* `mod.CreatePhysicalObject("New spawned brick", mod.LoadSprite("NewBrickSprite.png", 10, FilterMode.Point));`