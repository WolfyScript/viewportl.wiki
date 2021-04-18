Buttons are rendered as items into the inventory.  
They can be configured to execute Actions on click, manipulate the ItemStack to render, and more.



## Button Functions
Buttons can contain specific functions that are called when clicked, rendered, etc.

- [ButtonAction](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonAction): Called when affected by InventoryInteractEvent
- [ButtonPostAction](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonPostAction): Called 1 tick after ButtonAction. But only if ButtonAction was actually called!
- [ButtonPreRender](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonPreRender): Called before the Button is rendered, with inventory from the previous render.
- [ButtonRender](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonRender): Called whenever the Button is rendered.




## Buttons

There are a couple of different types of Buttons that you can use.

### DummyButton
They just display an ItemStack without any action on click.
The ItemStack can be manipulated using the [ButtonRender](https://github.com/WolfyScript/WolfyUtilities/wiki/ButtonRender).

### ActionButton
Those are the most customizable Buttons.  
They can run actions when clicked, manipulate the ItemStack it renders, and more.
See [Button Functions](https://github.com/WolfyScript/WolfyUtilities/wiki/Buttons#button-functions) to see what can be configured.

### ToggleButton
This Button requires two ButtonStates that are static and won't change and will toggle between them each interaction.


### ChatInputButton
As the name suggest, the functionality is to prompt the player for chat input, receive it and use it.  

### MultipleChoiceButton
The main use of this Button is when you need a Button with multiple states, that don't change, and you can go through by clicking.

