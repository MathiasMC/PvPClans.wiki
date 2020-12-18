# Command permissions

**Main plugin command:** `/pvpclans`, `/pvpclan`, `/clans`, `/clan`.

`<>` - required, `()` - optional.

> `pvpclans`<br>
> Description: Main command permission node.<br>
> **Note:** Without this node, there will be no access to any command.

> `pvpclans.*`<br>
> Description: Full access.

## Player commands

> `pvpclans.player.*`<br>
> Description: Access to all player commands.

> `/pvpclans help`<br>
> `pvpclans.player.help`<br>
> Description: Opens help page.

## Admin commands

> `pvpclans.admin.*`<br>
> Description: Access to all admin commands.

> `/pvpclans help`<br>
> `pvpclans.admin.help`<br>
> Description: Opens help page.

> `/pvpclans reload`<br>
> `pvpclans.admin.reload`<br>
> Description: Reload plugin configuration.

> `/pvpclans message <player> <message>`<br>
> `pvpclans.admin.message`<br>
> Description: Sends a message to a player.

> `/pvpclans broadcast null/<permission> <message>`<br>
> `pvpclans.admin.broadcast`<br>
> Description: Sends a broadcast message.<br>
> `null` - for all players.<br>
> `permission` - only players with a specific permission node will see the message.

> `/pvpclans coins <player> (+/-)<amount>`<br>
> `pvpclans.admin.xp`<br>
> Description: Adds/removes/sets XP to a player.

> `/pvpclans xp <player> (+/-)<amount>`<br>
> `pvpclans.admin.xp`<br>
> Description: Adds/removes/sets XP to a player.