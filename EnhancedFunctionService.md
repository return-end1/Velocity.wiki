This Service creates functions to be simpler to work with and as always speed up development!

There are no Settings.
Go to the bottom of the page to see the object of a EnhancedFunction
___
```
EnhancedFunctionService:new(func, code)
```
Arguments:
* `function` : **func** - The function to make enhanced
* `string` : **code** - The internal code for it, used for referencing. Defaults to Function_n

Returns:
* `table` : The newly created EnhancedFunction
___
```
EnhancedFunctionService:get(code)
```
Arguments:
* `string` : **code** - The internal code of the function

Returns:
* `table` : The corresponding enhanced function
___
```
EnhancedFunctionService:destroy(code)
```
Arguments:
* `string` : **code** - The internal code of the function

Returns:
* `nil` : Nothing
___
```
EnhancedFunctionService:destroyAll()
```
Arguments:
* `nil` : Nothing

Returns:
* `nil` : Nothing
___
# EnhancedFunction object:
```
{
    Function = nil,
    Code = "",
    Returned = {},
    DidSucceed = false,
    ErrorMessage = "",
    RetryCount = 0
}
```
___
# EnhancedFunction functions:
```
:run()
```
Arguments:
* `any` : The arguments to call the function with, Returned is set to what it returns

Returns:
* `table` : self
```
:prun()
```
Arguments:
* `any` : The arguments to pcall the function with, Returned is set to what it returns. DidSucceed will be if the function succeeds, ErrorMessage will be the error message if it doesn't succeed & RetryCount will be incremented.

Returns:
* `table` : self
```
:get()
```
Arguments:
* `nil` : Nothing

Returns:
* `any` : The unpacked Returned

