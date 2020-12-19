##### You can listen on the event (dont use execute if you listen) or create your own with the execute();
```java
Takes one "Clan", amount to set

ClanMemberSizeEvent clanMemberSizeEvent = new ClanMemberSizeEvent(clan, amountToSet);
clanMemberSizeEvent.execute();

@EventHandler
public void onEvent(ClanMemberSizeEvent e) {

}

```