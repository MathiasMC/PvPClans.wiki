##### You can listen on the event(dont use execute if you listen) or create your own with the execute(); to execute the action, getResponse(); returns state of the action
```java
Takes two "ClanPlayer", first one is the player to add, last is the clan player

ClanAcceptEvent clanAcceptEvent = new ClanAcceptEvent(toAdd, clanPlayer, clan);
clanAcceptEvent.execute();

@EventHandler
public void onAccept(ClanAcceptEvent e) {
  switch (e.getResponse()) {
  case LIMIT:

    break;
  case SUCCESS:

    break;
  }
}

```