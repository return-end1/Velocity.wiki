OOPService will make Object Orientated Programming as easy as ABC, that is if you know the alphabet.

This Service has no Settings, as none are needed.
___
```
OOPService:CreateObjectType(tbl, name, extends)
```
Arguments:
* `table` : **tbl** - The table the object type should use.
* `string` : **name** - The name of the object type, if none is given then the name is defaulted to `ObjectType_n`
* `table` : **extends** - What the table should extend/inherit from, this isn't required.

Returns:
* `table` : The table given that now does extend from the table which it was given to extend from.
* `string` : The ObjectType name
___