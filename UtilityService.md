This Service has many utilities to help speed up development!

Most of these functions have no place in any other Service, furthermore this Service is like a 'misc' Service.
___
```
UtilityService:GetChildrenOfA(class, instance)
```
Arguments:
* `table` / `string` : **class** - The ClassName of instances to pick; can be an array of ClassNames
* `Instance`(`any`) : **instance** - The Instance of whom's children to loop through

Returns:
* `table` : The corresponding array of children
___
```
UtilityService:GetDescendantsOfA(class, instance)
```
Arguments:
* `table` / `string` : **class** - The ClassName of instances to pick; can be an array of ClassNames
* `Instance`(`any`) : **instance** - The Instance of whom's descendants to loop through

Returns:
* `table` : The corresponding array of descendants
