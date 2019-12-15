Are RemoteEvents a pain? Fear not, this service will do it all for you!

No settings neither.
___
```
CommunicationService:new(name)
```
Arguments:
* `string` : **name** - The name of the event, defaults to RemoteEvent_n

Returns:
* `Instance`(`RemoteEvent`) : The newly created event
___
```
CommunicationService:connect(name, doWait, func)
```
Arguments:
* `string` : **name** - The name of the RemoteEvent
* `boolean` : **doWait** - If it should wait for the event to be existant
* `function` : **func** - The function to connect on an event of the RemoteEvent

Returns:
* `RBXScriptSignal` : The connection, which can be `:Disconnect`'d
___