## Modification
To add your item to the game, you need to create your own modification.
To do this, you need to write the following code: `ModAPI.Modification Modification = new ModAPI.Modification("Test Item", "Brick");`


In the modification, you should pass the name of the object and the object on the basis of which it will be created (Must be in the original game). Note that you should create the modification in the "Main" method. Otherwise, you will fail.

## Modification tools

To create a modification, you will definitely need to load textures, sprites, sounds. For this, the following methods were created:
* Modification.LoadSprite(string Path, int PixelsPerUnit, Filter filterMode)
* Modification.LoadTexture(string Path, Filter filterMode)
* Modification.LoadSound(string Path)
* Modification.CreatePhysicalObject(string name, Sprite sprite)

These methods should be accessed through a modification instance.

Example: 
`
ModAPI.Modification Modification = new ModAPI.Modification("Test Item", "Brick");
Sprite sprite = Modification.LoadSprite("ItemSprite.png", 10, FilterMode.Point);
`