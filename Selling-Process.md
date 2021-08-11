## Sales Counters

When the player is ready to sell, they bring the bottle or keg to the sales counters on the ground floor. They then place the item on one of the counters. After a short period (20-30 seconds), the item is sold, and replaced with a pile of gold coins equal to the sales value of the item being sold. When the player picks these coins up, the value is added to the player's account.

The gameplay experience rationale for the random time period is to simulate the semi-randomness of foot traffic through a retail store.

Players can freely remove items from the sales counters if they have not yet sold, if they change their mind.

## Technical Implementation

The sales counters use the systems for carrying, moving & changing parent as described in [Interaction & Object Carrying](https://github.com/JohnPHealy/game-systems-project-DarraghMakesGames/wiki/Interaction-&-Object-Carrying).

When a sales counter detects that it has a child gameobject, it calculates the sale value of the item by checking the attached StorageManager script. It then begins a coroutine (SellItem). SellItem sets a random amount of time between 20 and 30 seconds and then waits that time. Once the timer is up, it destroys the object for sale and instantiates a "GoldPieces" object. It then does a SendMessage to the newly instantiated GoldPieces object to set the value of the coins correctly.