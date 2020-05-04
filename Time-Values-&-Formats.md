Minecraft uses game ticks to track time internally but it's not a particularly user friendly concept. Briefly, a tick in Minecraft is 0.2777777777(etc) seconds. It works out to exactly 1000 ticks per in-game hour and 24000 ticks per in-game day. Further 0 ticks represents the start of daylight (6:00 in-game) rather than midnight as one might expect. You can read more on this [here](https://minecraft.gamepedia.com/Day-night_cycle).

To simplify this for users, Player Time & Weather provides a conversion from Hours:Minute format as well as "event names" matching certain in-game events. These are described in this document.

## By Conventional Time Values
Player Time & Weather can accept conventional time values in 24-hour format or an hour value. Thus `8:30` is eight hours and thirty minutes after midnight and `10` is simply ten hours and zero minutes after midnight. Behind the scenes PT&W calculates the total number of minutes since midnight, multiplies by 16.6666, and rounds to a whole number of ticks before passing the result to Minecraft.

## By Event Name
Minecraft has certain specific events which happen at set times throughout the day. Remembering these events by name is often easier than remembering arbitrary tick counts or time values. For this reason some commands accept the following event names:

|   Name   | Conventional Time Value |
|:--------:|:-----------------------:|
| midnight | 00:00                   |
| sunrise  | 05:00                   |
| morning  | 06:00                   |
| day      | 07:00                   |
| noon     | 12:00                   |
| sunset   | 18:00                   |
| night    | 19:00                   |
