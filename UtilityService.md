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
___
```
UtilityService:CreateWeld(part1, part2)
```
Arguments:
* `table` / `Instance`(`BasePart`) : **part1** - The Part to weld as Part0, if it's a table then it must be an array of BaseParts to weld as Part1.
* `Instance`(`BasePart`) : **part2** - The Part to weld as Part1

Returns:
* `table` / `Instance`(`WeldConstraint`) : Returns the newly created WeldConstraint, will be an array of welds if part1 was an array of BaseParts
___
```
UtilityService:GetPartsWeldedWith(instance)
```
Arguments:
* `Instance`(`BasePart`) : **instance** - The part to find the parts welded with

Returns:
* `table` : The table of BaseParts it is welded with
___
```
UtilityService:GetFullObjectMass(object)
```
Arguments:
* `Instance`(`BasePart`) : **object** - The BasePart to get the mass of and the mass of it's descendants.

Returns:
* `number` : The full mass of the object given
___
```
UtilityService:GetServerType()
```
Arguments:
* `nil` : Nothing

Returns:
* `string` : The type of server it is, this will either be "VIP", "Reserved" or "Public"
* `number` : The UserId of the VIP server owner, will be nil if the server is Reserved or Public
