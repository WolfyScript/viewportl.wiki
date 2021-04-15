Buttons are rendered as items into the inventory.  
They can be configured to execute Actions on click, manipulate the ItemStack to render, and more.



## Button Functions
Buttons can contain specific functions that are called when clicked, rendered, etc.

- [ButtonAction](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonAction): Called when affected by InventoryInteractEvent
- [ButtonPostAction](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonPostAction): Called 1 tick after ButtonAction. But only if ButtonAction was actually called!
- [ButtonPreRender](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonPreRender): Called before the Button is rendered, with inventory from the previous render.
- [ButtonRender](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonRender): Called whenever the Button is rendered.




## Buttons

There are a couple of diferent types of Buttons that you can use.

### DummyButton
They just display an ItemStack without any action on click.
The ItemStack can be manipulated using the 
