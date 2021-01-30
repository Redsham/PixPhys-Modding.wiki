# Notification Class.

Function for creating a new notification:

`Notification.Controller.New(string Message, Notify.NotifyType Type)`

Notify types:
* Message
* Log
* Warning
* Error

Example:

`Notification.Controller.New("Hello world!", Notify.NotifyType.Message);`