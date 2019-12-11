This Service allows you to create tables which inherit from Instances with ease.

Note that this won't apply to the Instance directly but instead just for this table.
___
```
InstanceSandboxService:Create(instance, tbl, name)
```
Arguments:
* `Instance`(`any`) : **instance** - The instance to sandbox
* `table` : **tbl** - The table to inherit from the instance
* `string` : **name** - The reference name for the instance, defaulted to `SandboxedInstance_n`

Returns:
* `table` : The table inheriting from the instance
* `string` : The reference name
___
```
InstanceSandboxService:Get(name)
```
Arguments:
* `string` : **name** - The reference name of the sandboxed instance

Returns:
* `table` : The table inheriting from the instance
___
```
InstanceSandboxService:Destroy(name)
```
Arguments:
* `string` : **name** - The reference name of the sandboxed instance

Returns:
* `nil` : Nothing
___
```
InstanceSandboxService:Swap(instance, name)
```
Arguments:
* `Instance`(`any`) : **instance** - The instance to swap to inheriting
* `string` : The reference name of the sandboxed instance