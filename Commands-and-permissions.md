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

> `/pvpclans`<br>
> `pvpclans.player.clan`<br>
> Description: Opens clan gui.

> `/pvpclans help`<br>
> `pvpclans.player.help`<br>
> Description: Opens help page.

> `/pvpclans create <name>`<br>
> `pvpclans.player.create`<br>
> Description: Create a new clan.

> `/pvpclans invite <player>`<br>
> `pvpclans.player.invite`<br>
> Description: Invite a player to your clan.

> `/pvpclans accept <player>`<br>
> `pvpclans.player.accept`<br>
> Description: Accept a clan invite.

> `/pvpclans leave`<br>
> `pvpclans.player.leave`<br>
> Description: Leave the clan, you are in.

> `/pvpclans deny <player>`<br>
> `pvpclans.player.deny`<br>
> Description: Deny a invite.

> `/pvpclans kick <player>`<br>
> `pvpclans.player.kick`<br>
> Description: Kick a player.

> `/pvpclans delete`<br>
> `pvpclans.player.delete`<br>
> Description: Delete your clan.

> `/pvpclans chat <text>`<br>
> `pvpclans.player.chat`<br>
> Description: Use clan chat.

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
> `pvpclans.admin.coins`<br>
> Description: Adds/removes/sets Coins to a player.

> `/pvpclans xp <player> (+/-)<amount>`<br>
> `pvpclans.admin.xp`<br>
> Description: Adds/removes/sets XP to a player.

> `/pvpclans perk add <player> <perk> <number>, <number>`<br>
> `pvpclans.admin.perk`<br>
> Description: Add a perk to player clan.

> `/pvpclans perk remove <player> <perk>`<br>
> `pvpclans.admin.perk`<br>
> Description: Remove a perk from player clan.