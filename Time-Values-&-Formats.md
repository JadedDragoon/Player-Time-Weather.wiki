Minecraft uses game ticks to track time internally but it's not a particularly user friendly concept. Briefly, a tick in Minecraft is ![0.277-repeating-7](https://render.githubusercontent.com/render/math?math=0.2\overline{7}) in-game seconds. It works out to exactly 1000 ticks per in-game hour and 24000 ticks per in-game day. Further 0 ticks represents the start of daylight (6:00 in-game) rather than midnight as one might expect. You can read more on this [here](https://minecraft.gamepedia.com/Day-night_cycle).

To simplify this for users, Player Time & Weather accepts 24-hour Hours:Minutes format as well as "event names" matching certain in-game events. These are described in this document.

## By Conventional Time Values
Player Time & Weather can accept conventional time values in 24-hour format. Thus `8:30` is eight hours and thirty minutes after midnight and `10:00` is simply ten hours and zero minutes after midnight. Behind the scenes PT&W calculates the total number of minutes since midnight, multiplies by the number of ticks in an in-game minute (![16.66-repeating-6](https://render.githubusercontent.com/render/math?math=16.\overline{6})), and rounds to a whole number of ticks before passing the result to the Bukkit API.

## By Event Name
Minecraft has certain specific events which happen at set times throughout the day. Remembering these events by name is often easier than remembering arbitrary tick counts or time values. For this reason some commands accept the following event names:

|   Name   | Conventional Time Value | Time in Minecraft Ticks |
|:--------:|------------------------:|------------------------:|
| sunrise  |                   05:00 |                   23000 |
| morning  |                   06:00 |                       0 |
| day      |                   07:00 |                    1000 |
| noon     |                   12:00 |                    6000 |
| sunset   |                   18:00 |                   12000 |
| night    |                   19:00 |                   13000 |
| midnight |                   00:00 |                   18000 |

## Relative Time
The `/ptw rtset` command also uses these time formats, but it behaves a little differently from `/ptw tset`. If you give `rtset` an event name or a 24-hour formatted time Player Time & Weather will set your relative time in such a way that the _outcome_ is the specified time. However, if you give it a number of ticks it will advance your relative time by the number of ticks specified regardless of the result. In either case, once your apparent time is changed time will continue to advance along with the actual time... maintaining the relative adjustment between them.