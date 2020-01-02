Simple debugging, nice.

This Service has two settings:

**PrintTraceback** - If the ExtendedPrint should print the stack trace

**SeparatorSize** - How many dashes should be used to separate MarkerPrints
___
```
DebugService:ExtendedPrint(message)
```
Arguments:
* `string` : **message** - The message to include in the print.

Returns:
* `nil` : Nothing

This function will print:
```
Time: <seconds>:<minutes>:<hours>
Message: <message>
Traceback: <stack trace>
```
___
```
DebugService:MarkerPrint(message)
Arguments:
* `string` : **message** - The message to include in the print.

Returns:
* `nil` : Nothing

This function will print:
```
Count: <The count of Markers>
Message: <message>
```