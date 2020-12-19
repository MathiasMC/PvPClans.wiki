##### You can listen on the event(dont use execute if you listen) or create your own with the execute(); to execute the action, getResponse(); returns state of the action
```java
Takes one "ClanStats", amount

ClanWithdrawEvent clanWithdrawEvent = new ClanWithdrawEvent(clanStats, amount);
clanWithdrawEvent.execute();

@EventHandler
public void onEvent(ClanWithdrawEvent e) {
  switch (e.getResponse()) {
  case ENOUGH:

    break;
  case SUCCESS:

    break;
  }
}

```