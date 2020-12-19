##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanPlayer"

ClanModeratorEvent clanModeratorEvent = new ClanModeratorEvent(clanPlayer);
clanModeratorEvent.execute();

@EventHandler
public void onEvent(ClanModeratorEvent e) {

}

```