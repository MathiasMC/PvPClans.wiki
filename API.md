 * [Getting the instance](#Getting-the-instance)
 * [Methods](#Methods)
 * [ClanPlayer](#ClanPlayer)
 * [Clan](#Clan)
 * [ClanStats](#ClanStats)
 * [ClanAcceptEvent](#ClanAcceptEvent)
 * [ClanAddCoinsEvent](#ClanAddCoinsEvent)
 * [ClanAddXpEvent](#ClanAddXpEvent)
 * [ClanCreateEvent](#ClanCreateEvent)
 * [ClanDeleteEvent](#ClanDeleteEvent)
 * [ClanDenyEvent](#ClanDenyEvent)
 * [ClanInviteEvent](#ClanInviteEvent)
 * [ClanKickEvent](#ClanKickEvent)
 * [ClanLeaveEvent](#ClanLeaveEvent)
 * [ClanMemberEvent](#ClanMemberEvent)
 * [ClanMemberSizeEvent](#ClanMemberSizeEvent)
 * [ClanModeratorEvent](#ClanModeratorEvent)
 * [ClanRemoveCoinsEvent](#ClanRemoveCoinsEvent)
 * [ClanRemoveXpEvent](#ClanRemoveXpEvent)
 * [ClanRenameEvent](#ClanRenameEvent)
 * [ClanSetCoinsEvent](#ClanSetCoinsEvent)
 * [ClanSetXpEvent](#ClanSetXpEvent)
 * [ClanUpgradeEvent](#ClanUpgradeEvent)
 * [ClanWithdrawEvent](#ClanWithdrawEvent)
 * [ClanWithdrawMemberEvent](#ClanWithdrawMemberEvent)

# Getting the instance

You can get the api by using
```java
import me.MathiasMC.PvPClans.api.ClanAPI;
ClanAPI clanAPI = ClanAPI.getInstance();
```

# Methods

```java
clanAPI.getClanPlayer(UUID);
clanAPI.getClan(clanID);
clanAPI.getClans();
```

# ClanPlayer

This class holds clan information about the player and can be created or get by using

```java
ClanPlayer clanPlayer = ClanAPI.getInstance().getClanPlayer(uuid);

getUniqueId();
getName();
getClanID();
getResponse();

setClanID(long);
setResponse(Response.WithdrawType);
hasClan();
saveAsync();
```

# Clan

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

# ClanStats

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