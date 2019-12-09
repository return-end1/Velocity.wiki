
BanService allows for easy banning of players.
___
```
BanService:CheckBan(player)
```
Arguments:
* `Instance` : **player** - The player who to check the ban of

Returns:
* `boolean` - If they're banned or not
___
```
BanService:BanPlayer(player, reason)
```
Arguments:
* `Instance` : **player** - The player to ban
* `string` : **reason** - The reason of their ban, if nothing is given then it is defaulted to the set value of the Setting **BanDefaultReason**

Returns:
* `nil` - Nothing
___