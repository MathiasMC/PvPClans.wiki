This class holds all information about the player in the clan and can be created or get by using

```java
ClanStats clanStats = clanPlayer.getStats();

getUniqueId();
getCoins();
isShareCoins();
getXp();
getKills();
getDeaths();

setCoins(long);
setShareCoins(boolean);
setXp(long);
setKills(long);
setDeaths(long);
requestSave();
saveAsync();
```