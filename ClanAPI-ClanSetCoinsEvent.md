##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", coins to set, you can get it by the clan.getStats(UUID);

ClanSetCoinsEvent clanSetCoinsEvent = new ClanSetCoinsEvent(clanStats, coins);
clanSetCoinsEvent.execute();

@EventHandler
public void onEvent(ClanSetCoinsEvent e) {

}

```