##### You can listen on the event(dont use execute if you listen) or create your own with the execute(); to execute the action, getResponse(); returns state of the action
```java
Takes one "Clan", new name

ClanRenameEvent clanRenameEvent = new ClanRenameEvent(clan, name);
clanRenameEvent.execute();

@EventHandler
public void onEvent(ClanRenameEvent e) {
  switch (e.getResponse()) {
  case EXISTS:

    break;
  case NAME:

    break;
  case SUCCESS:

    break;
  }
}

```