_**Commands can only be used by a player in-game.**_

Permissions [here](https://github.com/JadedDragoon/Player-Time-Weather/wiki/Permissions).
***
### /ptw
_description_: Alias to /ptw status. \
_usage_: `/ptw`
***
### /ptw status
_description_: View your current Player Time & Weather status. \
_usage_: `/ptw status`
***
### /ptw tset
_description_: Set your personal (apparent) time. Locks Time. \
_usage_: `/ptw tset <time>`

`<time>` may be:
- a number of game ticks between `0` and `24000`
- a 24-hour formatted time between `00:00` and `24:00`
- a time period name such as `morning`, `day`, `noon`, or `night`

For more information see [Time Values & Formats](https://github.com/JadedDragoon/Player-Time-Weather/wiki/Time-Values-&-Formats).
***
### /ptw rtset
**description**: Set your relative personal (apparent) time. Does not lock time. \
**usage**: `/ptw rtset <time-offset>`

`<time-offset>` has the same format as `<time>` in `/ptw tset` except event names and 24-hour time values will set relative time so the result is the specified time while game ticks will adjust the relative time by the specified number of ticks.
***
### /ptw tsync
**description**: Synchronize your personal (apparent) time with the server (actual) time. \
**usage**: `/ptw tsync`
***
### /ptw wset
**description**: Set your personal (apparent) weather \
**usage**: `/ptw wset <CLEAR|DOWNFALL>`
***
### /ptw wsync
**description**: Synchronize your personal (apparent) weather with the server (actual) weather. \
**usage**: `/ptw wsync`
***
### /ptw sync
**description**: Synchronize both your personal time and weather with the server. \
**usage**: `/ptw sync`