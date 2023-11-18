spark's default configuration is to only save the `DataStores` when the server successfully shuts down. If your server unexpectedly crashes and spark cannot run through its disable phase, your `DataStore`s will not save and will keep the values from the last successful save state.

You can configure spark to autosave the `DataStore`s every x seconds. 

To do this add this code to your plugin entry:
```java
@Override
public void onBeforeFrameworkInitialize() {
    SparkContext.setBasePackage("com.github.spark.examples");
    SparkContext.setSaveInterval(5); // new line, parameters is the interval time spark will autosave the datastores
}
```