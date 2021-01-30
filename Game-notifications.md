# Notification Class.

Function for creating a new notification:

```cs
Notification.Controller.New(string Message, Notify.NotifyType Type)
```
```
Notify types:
• Message
• Log
• Warning
• Error
```

### Example
```cs
Notification.Controller.New("Hello world!", Notify.NotifyType.Message);
``
***