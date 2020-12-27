# Getting the instance

You can get the api by using
```java
import me.MathiasMC.PvPClans.api.ClanAPI;
ClanAPI clanAPI = ClanAPI.getInstance();
```

# Methods

```java
clanAPI.getClanPlayer(UUID);
Returns: ClanPlayer of the player

clanAPI.getClan(clanID);
clanAPI.getClan(UUID);
Returns: Clan of the clan ID/UUID

clanAPI.getClans()
Returns: List of all clans Map<Long, Clan>

clanAPI.getPlayerHead(UUID);
Returns: ItemStack of a player head

clanAPI.createClan(ClanPlayer, name);
Returns: false if already have a clan.

clanAPI.deleteClan(Clan);
```