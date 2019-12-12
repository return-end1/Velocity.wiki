
BanService allows for easy banning of players.

The setting, **BanDatastoreName**, decides what the Name of the DataStore should be.

This service uses DataStore2 from the ExtraModules.
___
```
BanService:CheckBan(player)
```
Arguments:
* `Instance`(`Player`) : **player** - The player who to check the ban of

Returns:
* `boolean` : If they're banned or not
* `string` : The reason of their ban
* `number` : The Time in seconds of their ban
___
```
BanService:BanPlayer(player, reason, banTime)
```
Arguments:
* `Instance`(`Player`) : **player** - The player to ban
* `string` : **reason** - The reason of their ban, if nothing is given then it is defaulted to the set value of the Setting **BanDefaultReason**
* `number` : **banTime** - The time, in seconds, of their ban; if a time ain't given then the ban will be perm

Returns:
* `nil` : Nothing
___
```
BanService:Init(bool)
```
Arguments:
* `boolean` : **bool** - Decides if the InbuiltEvent should be created, which then allows use for it via the **InbuiltEventsService**, the event name is `kickedBannedPlayer` with the parameter of who was kicked (`Instance` : **player**)

Returns:
* `RBXScriptSignal` : The connection of the PlayerAdded which can be `:Disconnect()`'d

Information:

Using this function activates the BanService to kick a player when they join if they're banned.
