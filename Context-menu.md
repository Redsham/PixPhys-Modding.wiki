# PhysicalObject.DefaultButtons
Method for adding a new button to the context menu:

```css
PhysicalObject.ContextMenuButtons.Add(new ContextMenuButton);
```

### Example
```css
gameObject.GetComponent<PhysicalObject>().ContextMenuButtons.Add(new ContextMenuButton("Test button", () =>
{
  Debug.Log("Hello world!");
}));
```

# ContextMenuButton
Class:
```cs
ContextMenuButton(string newTitle, Action newAction);
```

### Example
```cs
ContextMenuButton button = new ContextMenuButton("Test button", () =>
{
  Debug.Log("Hello world!");
});
```