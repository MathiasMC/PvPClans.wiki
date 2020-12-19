##### You can listen on the event(dont use execute if you listen) or create your own with the execute();
```java
Takes two "ClanPlayer" last one is the player you want to kick.

ClanKickEvent clanKickEvent = new ClanKickEvent(clanPlayer, target);
clanKickEvent.execute();

@EventHandler
public void onEvent(ClanKickEvent e) {

}

```