OOPService will make Object Orientated Programming as easy as ABC, that is if you know the alphabet.

This Service has no Settings, as none are needed.
___
```
OOPService:CreateObjectType(tbl, name, extends)
```
Arguments:
* `table` : **tbl** - The table the object type should use.
* `string` : **name** - The name of the object type, defaulted to `ObjectType_n` 
* `table` : **extends** - What the table should extend/inherit from, this isn't required.

Returns:
* `table` : The table given that now does extend from the table which it was given to extend from.
* `string` : The ObjectType name
___
```
OOPService:GetObjectType(name)
```
Arguments:
* `string` : **name** - The name of the ObjectType

Returns:
* `table` : The ObjectType
___
```
OOPService:DestroyObjectType(name)
```
Arguments:
* `string` : **name** - The name of the ObjectType

Returns:
* `nil` : Nothing
___
```
OOPService:CreateObject(name, objCode)
```
Arguments:
* `string` : **name** - The name of the ObjectType
* `string` : **objCode** - The object code of the object, defaults to `Object_n`

Returns:
* `table` : The newly created object
* `string` : The object code used for referencing
___
```
OOPService:GetObject(name, objCode)
```
Arguments:
* `string` : **name** - The name of the ObjectType
* `string` : **objCode** - The object code of the object

Returns:
* `table` : The object
___
```
OOPService:DestroyObject(name, objCode)
```
Arguments:
* `string` : **name** - The name of the ObjectType
* `string` : **objCode** - The object code of the object

Returns:
* `nil` : Nothing
___
```
OOPService:DestroyAllObjects(name)
```
Arguments:
* `string` : **name** - The name of the ObjectType

Returns:
* `nil` : Nothing