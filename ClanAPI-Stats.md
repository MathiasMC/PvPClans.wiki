This class holds all information about the player in the clan and can be created or get by using

```java
ClanStats clanStats = clan.getStats(UUID);

getUniqueId();
getClan();
getCoins();
isShare();
getXp();
getKills();
getDeaths();

setCoins(long);
setShare(boolean);
setXp(long);
setKills(long);
setDeaths(long);
requestSave();
saveAsync();
```