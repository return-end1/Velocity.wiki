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