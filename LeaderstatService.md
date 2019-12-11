This Service makes Leaderstats simple, very simple.

It has two Settings;

**LeaderstatsName** which decides the Name of the stats - defaultly "leaderstats".
**LeaderstatContainerType** which decides what type of Instance the container should be - defaultly "Folder"
___
```
LeaderstatService:MakeStats(player)
```
Arguments:
* `Instance`(`Player`) : **player** - The player to create the Leaderstats for.

Returns:
* `Instance`(`any`) : The new Leaderstats.
___
```
LeaderstatService:CreateStat(player, class, value, name)
```
Arguments:
* `Instance`(`Player`) : **player** - The player who's Leaderstats you should add this new Stat to
* `string` : **class** - ClassName of the new Stat, must be a ValueBase!
* `any` : **value** - The value of the new Stat
* `string` : **name** - The string name of this new Stat. 

Returns:
* `Instance`(`any`) : The new Stat
___
```
LeaderstatService:GetStatValue(player, name)
```
Arguments:
* `Instance`(`Player`) : **player** - The player of who's Leaderstats to look in
* `string` : **name** - The string name of the Stat to get the value from

Returns:
* `any` : The value of the Stat
___
```
LeaderstatService:DestroyStat(player, name)
```
Arguments:
* `Instance`(`Player`) : **player** - The player of who's Leaderstats to look in
* `string` : **name** - The string name of the Stat to destroy

Returns:
* `nil` : Nothing
___
```
LeaderstatService:UpdateStat(player, name, value)
```
Arguments:
* `Instance`(`Player`) : **player** - The player of who's Leaderstats to look in
* `string` : **name** - The string name of the Stat to change the value of
* `any` : **value** - The new value to set the Stat to

Returns:
* `any` : The new value of the Stat
___
```
LeaderstatService:IncrementStat(player, name, increment)
```
Arguments:
* `Instance`(`Player`) : **player** - The player of who's Leaderstats to look in
* `string` : **name** - The string name of the Stat to increment the value of (must be a NumberValue/IntValue)
* `number` : **increment** - The number to add to the Stat

Returns:
* `number` : The new value of the Stat
___
```
LeaderstatService:TimedIncrement(player, name, increment, duration, bool, callback)
```
Arguments:
* `Instance`(`Player`) : **player** - The player of who's Leaderstats to look in
* `string` : **name** - The string name of the Stat to increment the value of (must be a NumberValue/IntValue)
* `number` : **increment** - The number to add to the Stat
* `number` : **duration** - The duration between the increments
* `boolean` : **bool** - If true, then the `timedIncrement` InbuiltEvent will be fired *(see InbuiltEventsService)*
* `function` : **callback** - The function to call as a callback when the Stat has been incremented, the parameter is the new value.

Returns:
* `nil` : Nothing
