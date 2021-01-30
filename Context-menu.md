# PhysicalObject.DefaultButtons
Method for adding a new button to the context menu:

`PhysicalObject.DefaultButtons.Add(new ContextMenuButton);`

# ContextMenuButton

`ContextMenuButton(string newTitle, Action newActions);`

**Example:**

`ContextMenuButton button = new ContextMenuButton("Test button", () => { Debug.Log("Hello world!"); } );`