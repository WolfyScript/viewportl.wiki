CustomItems are wrappers for ItemStacks & items from other plugins (APIReferences, more about that below).  


They contain some various extra configuration that add extra features like custom equipment, custom durability, and other options that might require other plugins to work as expected.

### Register the CustomItem
To use the full potential of the CustomItem object, it is required to register it.  
`registries.getCustomItems().register(CustomItem object);`  
(See [Registry](../Registry))

### APIReference
The APIReference references an ItemStack from the registry, an external API, or Spigot.  
The default constructor uses the `VanillaRef` to reference a Spigot ItemStack.  

Following APIReferences are available:
- VanillaRef - Spigot ItemStack.
- WolfyUtilitiesRef - Links to CustomItem in the Registry. **Self references are not possible!**
- OraxenRef - Links to an item from Oraxen.
- ItemsAdderRef - Links to an item from ItemsAdder.
- MMOItemsRef - Links to an item from MMOItems.
- MythicMobsRef - Links to an item from MythicMobs.

## Block vanilla features
There are a couple of features that prevent players from placing the item (if it is a block), or from equipping it.

Preventing it from being used in vanilla recipes requires the plugin "CustomCrafting", see [Crafting related settings](https://github.com/WolfyScript/WolfyUtilities/wiki/CustomItems/#crafting-related-settings).

## Crafting related settings
These settings include `blockVanillaRecipes`, `consumed`, `craftRemain`, `replacement`, `durabilityCost`.  
Even though these settings are available and can be changed, they might require another plugin to properly function (CustomCrafting), because WU doesn't include a crafting system. 

#### Custom Furnace Fuel
You can set specific settings to allow the CustomItem to be used as fuel inside the Furnace.  

## Particle Content
You can set one particle animation for each type of equipment slot, that will be activated/deactivated accordingly.  
The animations must be done inside the JSON.  

### Settings
- Location `location`: Animation played on any kind of location, if no other type is available.
    - `animation`: The actual animation value.
- Block `block`: Animation played when the item is placed as a block.
    - `animation`: The actual animation value.
- Entity `entity`: Animation played on entities. (Currently not implemented).
    - `animation`: The actual animation value.
- Player `player`: Animations played on players. 
    - `animation`: The default animation used when no animation is available for the equipment slot.
    - `head`: Played when equipped on the head.
    - `chest`: Played when equipped on the chest.
    - `legs`: Played when equipped on the legs.
    - `mainHand`: Played when item is in main-hand.
    - `offHand`: Played when item is in off-hand.


