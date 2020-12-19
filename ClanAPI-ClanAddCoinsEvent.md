##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", coins to add, you can get it by the clan.getStats(UUID);

ClanAddCoinsEvent clanAddCoinsEvent = new ClanAddCoinsEvent(clanStats, coins);
clanAddCoinsEvent.execute();

@EventHandler
public void onAdd(ClanAddCoinsEvent e) {

}

```