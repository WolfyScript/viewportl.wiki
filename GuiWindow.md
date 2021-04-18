They contain local Buttons and manage the logic to render the Buttons into the inventory.  
Similar to the GuiCluster you need to create a class and extend it with your CustomCache type.

```java
public class YourWindow extends GuiWindow<YourCache> {

    public YourWindow(GuiCluster<YourCache> guiCluster, String key, int size) {
        super(guiCluster, key, size);
    }

    @Override
    public void onInit() {
        //Called on initialization. Used to register Buttons.
        registerButton();
    }

    @Override
    public void onUpdateSync(GuiUpdate<YourCache> guiUpdate) {
        //Updated sync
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
