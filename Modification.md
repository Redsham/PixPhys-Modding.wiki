## Adding a new modification item.
Use this code:
```cs
new Modification(string itemName, string originalItemName);
```

### Example
```cs
Modification mod = new Modification("New brick", "Brick"); //Use this variable for the next functions.
```

###### **Please note: you must create a new modification in the Main method.**

## Loading custom files.
To load **sprites**/**textures**/**sounds** you have to use a special methods:
```cs
mod.LoadSprite(string Path, int PixelsPerUnit, Filter filterMode);        // Load sprite
mod.LoadTexture(string Path, Filter filterMode);                          // Load texture
mod.LoadSound(string Path);                                               // Load sound (wav)
```

### Example
```cs
Sprite sprite = Modification.LoadSprite("TestSprite.png", 10, FilterMode.Point);
```

## Spawning a new physical object.
Use this code:
```cs
mod.CreatePhysicalObject(string name, Sprite sprite);
```

###### This function returns the GameObject.

### Example
```cs
mod.CreatePhysicalObject("New spawned brick", mod.LoadSprite("NewBrickSprite.png", 10, FilterMode.Point));
```