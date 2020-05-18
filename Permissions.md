**Note: Permissions are an experimental feature and are not guaranteed to work with all permissions plugins. Also see Known Issues below. If you experience any issues with them please [submit a ticket](https://github.com/JadedDragoon/Player-Time-Weather/issues).**

_Permissions were added in 0.5.0_b1_

_Player Time & Weather officially supports [LuckPerms](https://luckperms.net/)._

## Overarching Design

Player Time & Weather is meant to require no configuration of any kind to get a functioning, sane setup. This includes no need to allow permissions. For this reason, all permissions are allowed by default via the `ptw.*` node. Any server operator wishing for more fine-grained control should globally deny the `ptw.*` node and then individually re-allow specific command permissions in the desired contexts.

The `ptw.status` node is required for any command of the plugin to function.

## Permissions List

| permission node | commands                        |
|:----------------|:-------------------------------:|
| ptw.*           | _all_ (see [Known Issues](https://github.com/JadedDragoon/Player-Time-Weather/wiki/Permissions#known-issues))        |
| ptw.status      | /ptw & /ptw status _(required)_ |
| ptw.tset        | /ptw tset                       |
| ptw.rtset       | /ptw rtset                      |
| ptw.wset        | /ptw wset                       |
| ptw.sync        | /ptw sync                       |
| ptw.tsync       | /ptw tsync                      |
| ptw.wsync       | /ptw wsync                      |


## Known Issues
* *bPermissions* && *GroupManager*:
  * Global negation of `ptw.*` does not work as intended. It disables all commands as expected but then cannot be overridden to allow commands individually. I do not know if this is an issue with these plugins or an issue with the underlying SuperPerms in bukkit/spigot. **Workaround**: globally negate specific command permissions instead... then re-allow them in specific contexts as needed