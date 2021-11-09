CustomItems are basically wrappers for ItemStacks.    

They contain some various extra configuration that add extra features like custom equipment, custom durability, and other options that might require other plugins to work as expected.

The CustomItem class is very useful when you need to save items to config and/or want to add custom functionality to items.  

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






