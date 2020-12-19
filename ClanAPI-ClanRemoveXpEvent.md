##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", xp to remove, you can get it by the clan.getStats(UUID);

ClanRemoveXpEvent clanRemoveXpEvent = new ClanRemoveXpEvent(clanStats, setXp);
clanRemoveXpEvent.execute();

@EventHandler
public void onEvent(ClanRemoveXpEvent e) {

}

```