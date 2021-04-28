The GuiCluster contains global Buttons and child GuiWindows.

To create a GuiCluster you need to create a class that extends it.
```java
public class YourCluster extends GuiCluster<YourCache> {

    public YourCluster (InventoryAPI<YourCache> inventoryAPI, String id) {
        super(inventoryAPI, id);
    }

    @Override
    public void onInit() {
        //Called on initialization! Used to register GuiWindows and Buttons.
        registerWindow();
        registerButton();
    }

}
```

The Buttons can be registered inside the onInit().  
They are registered globally, which means they can be accessed by all child GuiWindows and GuiWindows of other GuiClusters.

To register the GuiCluster into the InventoryAPi see [here](https://github.com/WolfyScript/WolfyUtilities/wiki/InventoryAPI#register-guicluster)!