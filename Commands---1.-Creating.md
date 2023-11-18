Adding commands is easy in spark.

> Note: For best practices create a separate package for all of your commands. It is Ideal to create a package for each command root as well.

Lets walk through creating a shop.

```java
package com.plugin.example.commands.shop;

@CommandHandler(name = "shop", description = "buy/sell items", root = true)
public class ShopRootCommand implements Command {

}
```

```java
@CommandHandler(name = "shop", description = "buy/sell items", root = true)
```
This line tells spark that this class is a command. When spark initializes, it will scan your project for these annotations, and it will create commands starting from `root = true` commands. 

Every command requires this method to be implemented:
```java
public boolean onCommand(CommandContext context) {
    return false;
}
```

This is the default method that will run when a command is executed and there are no subcommands matching a string

Whole file:
```java
package com.plugin.example.commands.shop;

@CommandHandler(name = "shop", description = "buy/sell items", root = true)
public class ShopRootCommand implements Command {
    public boolean onCommand(CommandContext context) {
        context.playerCommandEvent().player().sendMessage("shop command!");
        return false;
    }
}
```

When a player enters the `/shop` command, our method will run and the player will receive a message!