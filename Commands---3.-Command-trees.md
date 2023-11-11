Commands can get complicated quickly and can end up with tree like structures. If you want to have subcommands within subcommands you can do this too. 

Current shop:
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

Say we wanted to have a new route called `admin` that could have multiple subcommands within it. Say we want `/shop admin add-item` to allow admins to modify the shop.

Here you would create another class within your commands shop package: say `ShopAdminCommands`.

```java
package com.plugin.example.commands.shop;

@CommandHandler(name = "admin")
public class ShopAdminCommands implements Command {
    public boolean onCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("admin command!");
        return false;
    }

    @CommandHandler(name = "add-item", description = "usage: add-item [item-id] [amount]")
    public boolean onAddItemCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("add item command!");
        return false;
    }
}
```

Then, in your root shop class:
```java
@CommandHandler(name = "shop", description = "buy/sell shop items", root = true)
public class ShopCommandRoot implements Command {

    public boolean onCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("shop command!");
        return false;
    }

    @CommandHandler(name = "admin")
    public ShopAdminCommands adminCommands;

    @CommandHandler(name = "buy", description = "usage: /shop buy [item-id] [amount]")
    public boolean onBuyCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("buy command!");
        return false;
    }
```

This line: 
```java
@CommandHandler(name = "admin")
public ShopAdminCommands adminCommands;
```

Tells spark that `/shop admin` is a class that contains more commands!

Now when the player enters: `/shop admin`, the `onCommand` method in `ShopAdminCommands` will run!

Or when the player enters:  `/shop admin add-item` the `onAddItemCommand` method in `ShopAdminCommands` will run!

Or when the player enters: `/shop admin hello`, since there is no hello command, it defaults back to `onCommand`!