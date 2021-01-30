### PhysicalObject has multiple events:

* `OnUse` - Called when the object is being used.
* `OnUseUpdate` - Called every frame when the object is in use.
* `OnEndUse` - Called when the object ends.

### Example
```cs
gameObject.GetComponent<PhysicalObject>().OnUse += () =>
{
  Debug.Log("Use");
};
```