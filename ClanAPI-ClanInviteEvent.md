##### You can listen on the event(dont use execute if you listen) or create your own with the execute();
```java
Takes two "ClanPlayer" last one is the player you want to invite.

ClanInviteEvent clanInviteEvent = new ClanInviteEvent(clanPlayer, target);
clanInviteEvent.execute();

@EventHandler
public void onEvent(ClanInviteEvent e) {
  switch (e.getResponse()) {
  case LIMIT:

    break;
  case SUCCESS:

    break;
  }
}

```