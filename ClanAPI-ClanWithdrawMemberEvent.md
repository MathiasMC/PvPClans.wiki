##### You can listen on the event(dont use execute if you listen) or create your own with the execute(); to execute the action, getResponse(); returns state of the action
```java
Takes one "Clan", amount

ClanWithdrawMemberEvent clanWithdrawMemberEvent = new ClanWithdrawMemberEvent(clan, amount);
clanWithdrawMemberEvent.execute();

@EventHandler
public void onEvent(ClanWithdrawMemberEvent e) {
  switch (e.getResponse()) {
  case ENOUGH:

    break;
  case SUCCESS:

    break;
  }
}

```