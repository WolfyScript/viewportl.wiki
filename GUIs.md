### CustomCache
You'll see that many components part of the InventoryAPI are using the CustomCache object.  
It allows to cache data for players, which might be important for the functionality of your GUI.  
For each player, the API will create a new CustomCache instance.

By default, the CustomCache class doesn't contain lots of flexibility, so for more advanced usage, you should create your own class.
```java
public class YourCache extends CustomCache {
    
    public YourCache() {
        super();
    }   

}
```
And then set your class to the InventoryAPI. (Best in your plugins constructor!)
```java
api.setInventoryAPI(new InventoryAPI<>(plugin, api, YourCache.class));
```

<br>

### Structure
The GUI API follows a structure to make it consistent as possible and easily manageable.

It has the following main parts:
- [InventoryAPI](https://github.com/WolfyScript/WolfyUtilities/wiki/InventoryAPI) - contains all of the data and is the parent of everything.
- [GuiCluster](https://github.com/WolfyScript/WolfyUtilities/wiki/GuiCluster) - a cluster of multiple GuiWindows.
- [GuiWindow](https://github.com/WolfyScript/WolfyUtilities/wiki/GuiWindow) - a window that contains all the logic and buttons to render the items into the Inventory.
- [Buttons](https://github.com/WolfyScript/WolfyUtilities/wiki/Buttons) - used to render interactive ItemStacks into the GUI.

 