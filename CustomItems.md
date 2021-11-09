CustomItems are basically wrappers for ItemStacks.    

They contain some various extra configuration that add extra features like custom equipment, custom durability, and other options that might require other plugins to work as expected.

To use the full potential of the CustomItem object, it is required to register it.  
`Registry.CUSTOM_ITEMS.register(CustomItem object);`

Each CustomItem has an APIReference, this references an ItemStack from an external API or from Bukkit itself.  
The default constructor uses the `VanillaRef` to reference a Bukkit ItemStack.  

Following APIReferences are available:
- VanillaRef - Bukkit ItemStack.
- WolfyUtilitiesRef - Links to a registered CustomItem. Warning: A CustomItem can't reference itself!
- OraxenRef - Links to an item from Oraxen.
- ItemsAdderRef - Links to an item from ItemsAdder.
- MMOItemsRef - Links to an item from MMOItems.
- MythicMobsRef - Links to an item from MythicMobs.

### Block vanilla features
There are a couple of features that prevent players from placing the item (if it is a block), or from equipping it.

Preventing it from being used in vanilla recipes requires the plugin "CustomCrafting", see [Crafting related settings](https://github.com/WolfyScript/WolfyUtilities/wiki/CustomItems/#crafting-related-settings).

### Crafting related settings
These settings include `blockVanillaRecipes`, `consumed`, `craftRemain`, `replacement`, `durabilityCost`.  
Even though these settings are available and can be changed, they might require another plugin to properly function (CustomCrafting), because WU doesn't include a crafting system. 

#### Custom Furnace Fuel
You can set specific settings to allow the CustomItem to be used as fuel inside the Furnace.  




