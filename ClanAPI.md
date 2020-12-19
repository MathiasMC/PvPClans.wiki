# Getting the instance

You can get the api by using
```java
import me.MathiasMC.PvPClans.api.ClanAPI;
ClanAPI clanAPI = ClanAPI.getInstance();
```

# Methods

```java
clanAPI.getClanPlayer(UUID); # ClanPlayer
clanAPI.getClan(clanID); # Clan
clanAPI.getClans() # Map<Long, Clan>
clanAPI.getPlayerHead(UUID); # ItemStack
```