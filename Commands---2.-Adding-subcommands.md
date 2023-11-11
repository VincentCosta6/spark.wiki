For more complex commands, you may want to have additional "subcommands" to make your logic smaller and easier to read.

For example, in our shop command, we may want to have a `/shop buy` command. Adding subcommands in spark is very easy:
```java
package com.plugin.example.commands.shop;

@CommandHandler(name = "shop", description = "buy/sell items", root = true)
public class ShopRootCommand implements Command {
    public boolean onCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("shop command!");
        return false;
    }

    @CommandHandler(name = "buy", description = "usage: /shop buy [item-id] [amount]")
    public boolean onBuyCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("buy command!");
        return false;
    }
}
```

Now when the player enters `/shop buy`, the `onCommand` method will be skipped, but `onBuyCommand` will run instead!

If the player enters `/shop hello`, they will be routed to the `onCommand` route, since the `hello` command doesnt exist onCommand acts as a default!