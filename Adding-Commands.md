Adding commands is easy in spark, especially with commands v2. For best practices create a separate package for all of your commands. Ideally create a package for each command root as well.

Lets walk through creating a shop.

Before we get started, commands v2 requires some modification to your main class.

Add a new override method in your main class:
```java
package com.plugin.example;

public final class PluginEntry extends SparkPlugin {
    @Override
    public void onBeforeFrameworkInitialize() {
        SparkContext.setBasePackage("com.plugin.example");
    }
}
```

This tells spark where to start scanning for annotations. You should set your base package to the highest level package in your project.

Now that weve told spark where to search for annotations, we can add a new command in our commands package.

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