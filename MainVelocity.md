MainVelocity is the table which is returned after `:Init()`'ing the CoreVelocity.
___
```
MainVelocity:GetService(str)
```
Arguments:
* `string` : **str** - string name of the velocity service.

Returns:
* `table` : The velocity service.
___
```
MainVelocity:AddService(module)
```
Arguments:
* `Instance`(`ModuleScript`) : **module** - the module of what to add as a velocity service.

Returns:
* `nil` : Nothing
___
```
MainVelocity:GetModule(id)
```
Arguments:
* `string` / `number` : **id** - The module to require,  if it is a string then it'll search for that inside ExtraModules - if then it finds it to be a NumberValue/IntValue then it'll require it's value otherwise if it's a ModuleScript then it'll require that. Lastly, if it's a number then it'll just require that.

Returns:
* `any` : What the module returns.
___
```
MainVelocity:AddModule(module)
```
Arguments:
* `Instance`(`ModuleScript`/`NumberValue`/`IntValue`) : **module** - Adds the given ModuleScript to the ExtraModules, it can also be a NumberValue/IntValue.

Returns:
* `nil` : Nothing