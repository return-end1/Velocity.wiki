This Service is a small one, however it provides all the InbuiltEvents without you having to index them yourself.
___
To use this module you can either do:
```
InbuiltEventsService.EventName
```
or
```
InbuiltEventsService["EventName"]
```
or
```
InbuiltEventsService("EventName")
```
They all function the same way, returning an `RBXScriptSignal` which you can `:Connect()` upon.
___

These are all the events available/how to unlock them:
___
`playerAdded` 
Parameters:
* `Instance`(`Player`) - The player who joined.

Unlocked:

When `:Init()`'ing the CoreVelocity, giving the `doHandle` argument as true unlocks this.
___
`characterAdded`
Parameters:
* `Instance`(`Player`) - The player who the character belongs to.
* `Instance`(`Model`) - The character model which just newly spawned.

Unlocked:

When `:Init()`'ing the CoreVelocity, giving the `doHandle` argument as true unlocks this.
___
`kickedBannedPlayer`
Parameters:
* `Instance`(`Player`) - The player who was kicked because they were banned.
* `string` - The reason of why they're banned

Unlocked:

When `:Init()`'ing the BanService, setting the `bool` argument to true unlocks this
___
`timedIncrement`
Parameters:
* `Instance`(`Player`) - The player whom the Leaderstats belong to
* `Instance`(`ValueBase`) - The Stat which was incremented
* `number` - The new value of the Stat

Unlocked:
After using `:TimedIncrement` of LeaderstatService, with the `bool` argument true