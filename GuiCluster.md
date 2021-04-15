The GuiCluster contains global Buttons and child GuiWindows.

The Buttons can be registered inside the onInit().  
They are registered globally, which means they can be accessed by all child GuiWindows and GuiWindows of other GuiClusters.

```java
@Override
public void onInit() {
    registerWindow();
    registerButton();
}
```

