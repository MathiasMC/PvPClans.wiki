##### You can listen on the event(dont use execute if you listen) or create your own with the execute();
```java
Takes one "Clan"

ClanDeleteEvent clanDeleteEvent = new ClanDeleteEvent(clan);
clanDeleteEvent.execute();

@EventHandler
public void onEvent(ClanDeleteEvent e) {

}

```