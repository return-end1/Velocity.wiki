Need to setup inputs for anything in your game? Sorted!

No settings.
___
```
InputService:Bind(input, state, func, name)
```
Arguments:
* `EnumItem` / `table` : **input** - The Enum KeyCode or UserInputType to bind to, or an array of these Enumerations.
* `string` : **state** - The type of state to Bind to, each state has a priority higher than others:

Begin - 5

Change - 4

End - 3

Cancel - 2

None - 1
* `function` : **func** - The function to bind.
* `string` : **name** The name of the binding, defaults to Bind_n

Returns:
* `string` : The Name of the binding
___
```
InputService:Unbind(name)
```
Arguments:
* `string` : **name** - The string name of the binding

Returns:
* `nil` : Nothing
___
```
InputService:UnbindAll()
```
Arguments:
* `nil` : Nothing

Returns:
* `nil` : Nothing
___
```
InputService:GetEnabledType()
```
Arguments:
* `nil` : Nothing

Returns:
* `string` : The string name of the type enabled, will either be:

Accelerometer, Gamepad, Gyroscope, Keyboard, Touch, VR