They contain local Buttons and manage the logic to render the Buttons into the inventory.  
Similar to the GuiCluster you need to create a class and extend it with your CustomCache type.

```java
public class YourWindow extends GuiWindow<YourCache> {

    //These constants can be private because the Buttons are local and can only be accessed inside this GuiWindow! 
    private static final String YOUR_LOCAL_BUTTON = "your_local_button";

    public YourWindow(GuiCluster<YourCache> guiCluster) {
        super(guiCluster, YourCluster.YOUR_WINDOW.getKey(), 54); //Use the constant you defined in the the GuiCluster
    }

    @Override
    public void onInit() {
        //Called on initialization. Used to register Buttons.
        //For example create a dummy button and use the constant you defined on top!
        registerButton(new DummyButton(YOUR_LOCAL_BUTTON, Material.BARRIER));
    }

    @Override
    public void onUpdateSync(GuiUpdate<YourCache> update) {
        //Updated sync
        update.setButton(1, YOUR_LOCAL_BUTTON);
        update.setButton(2, YourCluster.YOUR_GLOBAL_BUTTON);
        //As you can see... it can get quite messy if you don't use constants!
        //You would have duplicate Strings everywhere and it makes it more difficult to maintain!
    }

    @Override
    public void onUpdateAsync(GuiUpdate<YourCache> update) {
        //Updated async
    }

}
```
### Buttons
Buttons registered inside a GuiWindow are only accessable in that GuiWindow.  
They can be registered using [registerButton(Button button)](https://github.com/WolfyScript/WolfyUtilities/blob/29eb55dbc0f9fac63323fe1b29712456b6716ae0/core/src/main/java/me/wolfyscript/utilities/api/inventory/gui/GuiWindow.java#L222).

<br>

### GuiUpdate
To make it easier to access the data of the one who caused the Update there is the GuiUpdate class.
It contains all the required data like CustomCache, GuiHandler, Player, etc. that you can use to update the inventory.

To set Buttons into the chat use: the 
- [setButton(int slot, String id)](https://github.com/WolfyScript/WolfyUtilities/blob/master/core/src/main/java/me/wolfyscript/utilities/api/inventory/gui/GuiUpdate.java#L95) to set a local Button.
- [setButton(int slot, NamespacedKey namespacedKey)](https://github.com/WolfyScript/WolfyUtilities/blob/master/core/src/main/java/me/wolfyscript/utilities/api/inventory/gui/GuiUpdate.java#L111) to set a global Button.
