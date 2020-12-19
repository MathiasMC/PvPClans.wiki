##### You can listen on the event(dont use execute if you listen) or create your own with the execute();
```java
Takes two "ClanPlayer" the last one is the player you want to deny

ClanDenyEvent clanDenyEvent = new ClanDenyEvent(clanPlayer, target);
clanDenyEvent.execute();

@EventHandler
public void onEvent(ClanDenyEvent e) {

}

```