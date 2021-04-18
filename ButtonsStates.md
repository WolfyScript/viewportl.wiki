Each Button consists of at least one ButtonState.  
These states describe the state a Button can be in. 
Their task is to: 
- To store all the necessary data to render it (id, GuiCluster, ItemStack), and
- to call Button Functions to run custom code.

Most of the Buttons provide a constructor without the need to create a new ButtonState object manually.  
Buttons like Toggle- and MultipleChoiceButtons require you to create new instances of the ButtonState.

Sometimes however it can be useful for other Buttons too, for example, if you want to use the language key of another ButtonState (To prevent duplicate language keys).



