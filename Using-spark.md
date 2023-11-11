In typical bukkit/paper/spigot plugin development you will have a main class that extends JavaPlugin. However you will be extending SparkPlugin.

In your main class:
```java
package com.xyz.project.main;

public final class PluginEntry extends SparkPlugin {

}
```

2. Congratulations, your plugin is now running spark!