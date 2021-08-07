## Dynamic Selection & Interaction

As the player can dynamically bring objects into the scene and destroy those same objects later, it was crucial that my interaction system be flexible and responsive. Rather than weighing the interaction system down with endless if/else checks, I built a system that uses a raycast to check what the player is looking at & whether it is interactable (SelectionManager script).

If the object the player is looking at is interactable, and the player presses the interact key (E), the SelectionManager script simply tells the object to execute its "Interacted" method. The SelectionManager script doesn't care what the Interacted method does on the selected object.

With this implemented, in order to introduce a new interactable item, I do not need to change anything about the SelectionManager script. I simply add new items, ensure they have one of the correct tags, and add an "Interacted" method to any of its classes.

## Object Carrying

Numerous objects, such as ingredients and bottles, can be carried by the player. When these objects are interacted with, they check the "CarriedObject" empty. This object is a child of the main camera and acts as the player's "Hand". When carryable objects are interacted with, they find the CarriedObject gameObject & checks whether it has children. If it does (the player is already carrying something), the object is not picked up. If CarriedObject has no children, the carryable object sets its position to that of CarriedObject and assigns itself as CarriedObject's child. It also sets the picked up object as kinematic and disables the mesh collider.

All of this is done by the PickupItem script. This script can be added to any new object, enabling pickup for that object.

This allows the player to pick up many different kinds of objects with 1 script, and also prevents picking up objects when the player is already carrying something.

The CarryingManager script, when the Drop Object button (Q) is pressed, simply checks if CarriedObject has any children. If it does, it removes the object as a child, removes the kinematic tag and reenables the mesh collider. The effect for the player is that the object simply drops from their hand.

## Combining Interaction & Object Carrying

These two systems can be combined in multiple ways, and this forms the backbone of my game's crafting and selling systems. For example - when the player interacts with a brewing vessel, the vessel checks the player's hand (CarriedObject). If the child of CarriedObject is an ingredient, it then adds the ingredient to itself. If the child of CarriedObject is a storage item (eg, bottle) it fills the bottle from itself.

## Examples

- The player interacts with the Honey shop. It checks the player's hand, finds it empty, and adds Honey to the player (removing the gold cost)
- The player interacts with the vessel. It checks the player's hand, finds the Honey, adds Honey's values to itself, and destroys the Honey
- The player picks up a bottle, walks to the vessel, and interacts. The vessel finds the bottle object in the player's hand, and fills it. The amount of liquid in the vessel is reduced by the capacity of the bottle.
- The player then walks the bottle to the sales counter. He interacts with the counter, which checks the player's hand. It then removes the bottle as a child of CarriedObject, moves it to itself, and sets it as a child of itself. The scripts for the sale of the bottle can then activate.

I have designed these systems to be as dynamic and scalable as possible. New interactable & carryable objects can be added ad infinium without changing the existing SelectionManager, PickupItem or CarryingManager scripts.