##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", xp to set, you can get it by the clan.getStats(UUID);

ClanSetXpEvent clanSetXpEvent = new ClanSetXpEvent(clanStats, setXp);
clanSetXpEvent.execute();

@EventHandler
public void onEvent(ClanSetXpEvent e) {

}

```