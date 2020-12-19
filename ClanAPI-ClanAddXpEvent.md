##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanStats", xp to add, you can get it by the clan.getStats(UUID);

ClanAddXpEvent clanAddXpEvent = new ClanAddXpEvent(clanStats, xpToAdd);
clanAddXpEvent.execute();

@EventHandler
public void onEvent(ClanAddXpEvent e) {

}

```