##### You can listen on the event(dont use execute if you listen) or create your own with the execute();
```java
Takes one "ClanPlayer"

ClanLeaveEvent clanLeaveEvent = new ClanLeaveEvent(clanPlayer);
clanLeaveEvent.execute();

@EventHandler
public void onEvent(ClanLeaveEvent e) {

}

```