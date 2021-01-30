# PhysicalObject.DefaultButtons
Method for adding a new button to the context menu:

```css
PhysicalObject.DefaultButtons.Add(new ContextMenuButton);
```

### Example
```css
gameObject.GetComponent<PhysicalObject>().DefaultButtons.Add(new ContextMenuButton("Test button", () =>
{
  Debug.Log("Hello world!");
}));
```

# ContextMenuButton
Class:
```cs
ContextMenuButton(string newTitle, Action newActions);
```

### Example
```cs
ContextMenuButton button = new ContextMenuButton("Test button", () =>
{
  Debug.Log("Hello world!");
});
```