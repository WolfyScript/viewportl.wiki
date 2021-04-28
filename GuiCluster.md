The GuiCluster contains global Buttons and child GuiWindows.

To create a GuiCluster you need to create a class that extends it.
```java
public class YourCluster extends GuiCluster<YourCache> {
    
    //Use a constant for your Cluster id
    public static final String KEY = "your_cluster";

    //Use a constant NamespacedKey for your windows
    public static final NamespacedKey YOUR_WINDOW = new NamespacedKey(KEY, "your_window");

    //The same for possible global Buttons
    public static final NamespacedKey YOUR_GLOBAL_BUTTON = new NamespacedKey(KEY, "your_global_button");

    public YourCluster (InventoryAPI<YourCache> inventoryAPI) {
        super(inventoryAPI, KEY);
    }

    @Override
    public void onInit() {
        //Called on initialization! Used to register GuiWindows and Buttons.
        registerWindow(new YourWindow(this));
        registerButton(new DummyButton(YOUR_GLOBAL_BUTTON.getKey(), Material.BARRIER));
    }

}
```
It's best practice to have a constant for your cluster id and use it across the plugin to prevent magical values!

The Buttons can be registered inside the onInit().  
They are registered globally, which means they can be accessed by all child GuiWindows and GuiWindows of other GuiClusters.

To register the GuiCluster into the InventoryAPi see [here](https://github.com/WolfyScript/WolfyUtilities/wiki/InventoryAPI#register-guicluster)!