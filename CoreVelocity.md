The CoreVelocicty is what's returned when you `require` Velocity.
____
```
CoreVeloicty:GetVersion()
```
Arguments:
* `nil` : Nothing

Returns: 
* `string` : The string which is printed when PrintOnInit is enabled, shows the slogan and version.
___
```
CoreVeloicty:SetSetting(str, val)
```
Arguments:
* `string` : **str** - string name of the Setting
* `any` : **val** - value to set the Setting

Returns:
* `nil` : Nothing
___
```
CoreVeloicty:GetSetting(str)
```
Arguments:
* `string` : **str** - string name of the Setting

Returns:
* `any` : The value of the Setting
___
```
CoreVeloicty:Init(doHandle)
```
Arguments:
* `boolean` : **doHandle** - If the module should handle most events such as PlayerAdded and CharacterAdded; some InbuiltEvents are enabled due to this.


Returns:
* `table` : The MainVelocity table, different on either the server or client.

Information:

This function will create the required Instances and Settings for the module, if it's already done this once it will not do it again.
*(doHandle will not matter when Inited for the second time or any more times)*