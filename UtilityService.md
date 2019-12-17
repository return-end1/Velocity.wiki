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
UtilityService:VectorClamp(vector, min, max)
```
Arguments:
* `Vector3` : **vector** - The Vector3 to clamp
* `number` : **min** - The minimum boundary
* `number` : **max** - The maximum boundary

Returns:
* `Vector3` : The new clamped Vector
___
```
UtilityService:RandomVector(min, max, seed)
```
Arguments:
* `number` : **min** - The minimum boundary, defaults to 0
* `number` : **max** - The maximum boundary, defaults to 1000
* `number` : **seed** - The seed of the random numbers, defaults to tick()

Returns:
* `Vector3` : The newly created random Vector3
___
```
UtilityService:ColorClamp(color, min, max)
```
Arguments:
* `Color3` : **color** - The Color3 to clamp
* `number` : **min** - The minimum boundary
* `number` : **max** - The maximum boundary

Returns:
* `Color3` : The new clamped Color3, constructed using the `Color3.new` constructor (as the R,G,B properties of a Color3 are in that format)
___
```
UtilityService:RandomColor(min, max, seed)
```
Arguments:
* `number` : **min** - The minimum boundary, defaults to 0
* `number` : **max** - The maximum boundary, defaults to 255
* `number` : **seed** - The seed of the random numbers, defaults to tick()

Returns:
* `Color3` : The newly created random Color3, constructed using the `Color3.fromRGB` constructor
___
```
UtilityService:GetServerType()
```
Arguments:
* `nil` : Nothing

Returns:
* `string` : The type of server it is, this will either be "VIP", "Reserved" or "Public"
* `number` : The UserId of the VIP server owner, will be nil if the server is Reserved or Public
