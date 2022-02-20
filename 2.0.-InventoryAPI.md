You can get the instance via the WolfyUtilities object.  
If you use the default CustomCache you need to use `InventoryAPI<CustomCache>` else `InventoryAPI<YourCache>`. Same for every object that requires the cache type.
```java
//For default cache
InventoryAPI<CustomCache> invAPI = api.getInventoryAPI(CustomCache.class);

//For your custom cache
InventoryAPI<YourCache> invAPI = api.getInventoryAPI(YourCache.class);
```

### Register GuiCluster
You can register your GuiClusters using the `registerCluster()` like:
```java
invAPI.registerCluster(new YourCluster(invAPI));
```