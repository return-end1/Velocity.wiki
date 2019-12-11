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
* `string` : **name** - The string name of the Stat

Returns:
* `any` : The value of the Stat