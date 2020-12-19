##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", coins to remove, you can get it by the clan.getStats(UUID);

ClanRemoveCoinsEvent clanRemoveCoinsEvent = new ClanRemoveCoinsEvent(clanStats, coins);
clanRemoveCoinsEvent.execute();

@EventHandler
public void onEvent(ClanRemoveCoinsEvent e) {

}

```