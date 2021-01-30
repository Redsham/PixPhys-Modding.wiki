# PhysicalObject.DefaultButtons
Method for adding a new button to the context menu:

`PhysicalObject.DefaultButtons.Add(new ContextMenuButton);`

**Example:**

`gameObject.GetComponent<PhysicalObject>().DefaultButtons.Add(new ContextMenuButton("Test button", () => { Debug.Log("Hello world!"); }));`

# ContextMenuButton

`ContextMenuButton(string newTitle, Action newActions);`

**Example:**

`ContextMenuButton button = new ContextMenuButton("Test button", () => { Debug.Log("Hello world!"); } );`