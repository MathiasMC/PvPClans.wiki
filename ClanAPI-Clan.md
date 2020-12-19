This class holds all information about the clan and can be created or get by using

```java
Clan clan = clanPlayer.getClan(); # hasClan();

getID();
getName();
getPrefix();
getLeader();
getModerators();
getMembers();
getLevel();
getMaxMembers();
getPerk(String);
getTimeStamp();

setName(String);
setPrefix(String);
setLeader(UUID);
setModerators(List<UUID>);
setLevel(long);
setMaxMembers(long);
setTimeStamp();
isLeader(UUID);
isModerator(UUID);
isMember(UUID);
isMemberLimit();
addModerator(UUID);
removeModerator(UUID);
addMember(UUID);
removeMember(UUID);
addPerk(String, long);
removePerk(String);
hasPerk(String);
getStats(UUID);
requestSave();
getCoins();
getKills();
getDeaths();
getXp();
saveAsync();
```