As Meddyglyn is a systems-heavy game, with lots going on, it's crucial that the player be able to easily find the properties of items.

When a player encounters an item they're unfamiliar with, they simply look at it (or hold it) and press the Examine button (R). When they do so, a UI panel will pop up, showing the object's name and important information about it. They can then close the UI panel with the same button (R). From a user perspective, this is much easier than having to remember multiple keybinds.

When examining ingredients, the player is told what flavours they add to mead. When examining a brewing vessel or storage (bottle / keg) it shows the flavours & strength of the brew inside.

## Technical Implementation - ExamineObject.cs

The examination system uses the carrying and selection systems detailed in [Interaction & Object Carrying](https://github.com/JohnPHealy/game-systems-project-DarraghMakesGames/wiki/Interaction-&-Object-Carrying). Using the Input System, when the player presses R (Examine key), the "Examine" method is called.

* First, the Examine() method checks if the Examine UI is active in the scene. If it is, calling this method closes the UI panel. 

* It checks if the player is carrying something (checks if the CarriedObject gameobject has > 0 children). If they are, the method gets a reference to the object being carried and uses SendMessage to trigger the Examine method on that object (ExamineItem class).

* If the player is not carrying anything, the Examine method uses the same raycast as in SelectionManager. If the player is looking at an interactable object, it then uses SendMessage to trigger the Examine method on that object.

### ExamineItem.cs

This script is attached to every item that can be examined.

When the Examine() method is called on this script;

* The script finds a reference to "examineHolder", the empty parent object of the UI panel. It then finds the first child of that empty (GetChild(0)) and sets it to active. This enables the examination UI panel on screen
* It then sends a reference of its own gameobject (ie, the object being examined) to ExamineUIUpdate.cs

### ExamineUIUpdate.cs

Once ExamineItem has passed a reference to the item being examined, this script retrieves the string information from the examined item and updates the text component of the appropriate gameobjects on the panel. 