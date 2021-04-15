Buttons are rendered as items into the inventory.  
They can be configured to execute Actions on click, manipulate the ItemStack to render, and more.



## Button Functions
Buttons can contain specific functions that are called when clicked, rendered, etc.

### ButtonAction
They execute code when affected by the InventoryInteractionEvent and return a boolean to cancel or allow the event.
```java
/**
 * @param <C> The type of the {@link CustomCache}
 */
public interface ButtonAction<C extends CustomCache> {

    /**
     * @param cache      The current cache of the GuiHandler.
     * @param guiHandler The current GuiHandler.
     * @param player     The current Player.
     * @param inventory  The original/previous inventory. No changes to this inventory will be applied on render!
     * @param slot       The slot in which the button is rendered.
     * @param event      The previous event of the click that caused the update. Can be a InventoryClickEvent or InventoryDragEvent
     * @return a boolean indicating whether the interaction should be cancelled. If true the interaction is cancelled.
     * @throws IOException if an error occurs on the execution.
     */
    boolean run(C cache, GuiHandler<C> guiHandler, Player player, GUIInventory<C> inventory, int slot, InventoryInteractEvent event) throws IOException;
}
```

### ButtonRender
Are called whenever the Button is rendered into the Inventory. They allow to manipulate the items and replace placeholders for example.
```java
/**
 * @param <C> The type of the {@link CustomCache}
 */
public interface ButtonRender<C extends CustomCache> {

    /**
     * Run when the button is rendered into the GUI.
     * The returned ItemStack will be set into the slot of the button.
     * Using the values HashMap you can replace specific Strings in the item names (e.g. replace placeholder from language file) with custom values.
     *
     * @param values       The HashMap, which contains the Strings, that will be replaced with it's value.
     * @param cache        The current cache of the GuiHandler
     * @param guiHandler   The current GuiHandler.
     * @param player       The current Player.
     * @param guiInventory The GUIInventory in which this render was called from.
     * @param itemStack    The current itemsStack of the button.
     * @param slot         The slot in which the button is rendered.
     * @param helpEnabled  Returns true if help is enabled.
     * @return The itemStack that should be set into the GUI.
     */
    ItemStack render(HashMap<String, Object> values, C cache, GuiHandler<C> guiHandler, Player player, GUIInventory<C> guiInventory, ItemStack itemStack, int slot, boolean helpEnabled);
}
```



## Buttons

There are a couple of diferent types of Buttons that you can use.

### DummyButton
They just display an ItemStack without any action on click.
The ItemStack can be manipulated using the 
