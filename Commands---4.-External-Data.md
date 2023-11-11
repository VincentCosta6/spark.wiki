It is very likely that youll need to access `DataStores` or other objects from within a command execution, this is where injection is very handy. 

Lets modify the `/shop` root command so it sends the player the amount of money they currently have. For this example we have already created a PlayerDataStore, which is a key-value store that contains the amount of money each player has.

```java

import com.google.inject.Inject; // you must use this import for `Inject`

@CommandHandler(name = "shop", description = "buy/sell shop items", root = true)
public class ShopCommandRoot implements Command {
    @Inject PlayerDataStore playerStore;

    public boolean onCommand(CommandContext context) {
        Player player = context.playerCommandEvent().player();
        PlayerState playerState = playerStore.getPlayerState(player);

        player.sendMessage("You have: $" + playerState.getCash());
        return true;
    }
}
```

When your command is registered, spark will see this line:

```java
@Inject PlayerDataStore playerStore;
```

looks for a PlayerDataStore and then injects the value into the variable. You can inject your own custom objects, though it is quite complex, see tutorial here