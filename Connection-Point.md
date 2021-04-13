##### > Part of [Connection System](https://github.com/Azule-RS/PixPhys-Modding/wiki/Connection-System)  
***
# General   
## Variables
`Value_Bool` just a bool variable.  
`Value_Color` just a color variable.  
`Value_Float` just a float variable.  
`Value_String` just a string variable.  
`Value_Vector2` just a 2 Dimentional Vector variable.  
## Action
`OnValueChanged` - Action. Works when variable changes.
## Functions
```C# 
SetValue(object _value)
``` 
This is used for setting value of connection point.  
`_value` is anything you want, but I recomend you to keep it within ConnectionDataType.  
```C#
DisconnectAll()
```
Just disconects any connection from connection point's HUD
```C#
Connect(int ConnectionID)
```
I think this is for connection between connections (by the way, this returns bool)
```C#
GetConnection(ConnectionPoint point)
```
Returns ConnectionData from connections
```C#
Constains(CollisionPoint point)
```
Idk
# HUD
## Variables (all variables are readOnly)
`Render` - SpriteRenderer of connectionPoint.  
`Collider` - CircleCollider of connectionPoint.  
`Point` - connectionpoint itself.  
`ActiveSelf` - Idk  
## Functions
```C#
HUD(SpriteRenderer render, CircleCollider2D collider, ConnectionPoint point)
```
Sets all variables and sets active hud. (Constructor)
```C#
SetActive(bool _bool)
```
Activates or deactivates connectionPoint's HUD
```C#
Update()
```
Updates state of ConnectionPoin HUD
```C#
UpdateSize()
```
Idk
```C#
GlobalSetActive(bool _bool)
```
Activates or deactivates all connectionPoints.
# ConnectionData (Under Construction)
## Variables (ReadOnly)
`Point_1`  
`IdPoint_1`  
`Point_2`  
`Render`  
`MaxDistance`  
## Functions
```C#
ConnectionData(ConnectionPoint point_1, ConnectionPoint point_2, LineRenderer render)
```
Class constructor.
```C#
Disconnect()
```
