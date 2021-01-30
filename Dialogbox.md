Function to show a new dialogbox:
```cs
DialogController.main.Show(string Title, DialogButton[] Buttons, DialogType type)
```
Getting entered variables:
```cs
DialogController.main.FieldString     //Get string
DialogController.main.FieldColor      //Get color
DialogController.main.FieldKey        //Get key
```

Standard color for the color picker.
```cs
DialogController.main.StartColor;
```


### Example
```cs
DialogController.main.Show("Hello", new DialogButton[]
{
  new DialogButton("OK", () =>
  {
    Debug.Log(DialogController.main.FieldString);
  }),
  new DialogButton("Cancel", () =>
  {
  })
}, DialogController.DialogType.Text);
```

## DialogButton
Class
```cs
DialogButton(string newTitle, Action newAction)
```
### Example
```cs
new DialogButton("OK", () =>
{
  Debug.Log("Hello world!");
}
```
## DialogType
Types list:
* Empty
* Text
* Number
* Color
* KeyTrigger

### Example

```cs
DialogController.DialogType.Text
```
