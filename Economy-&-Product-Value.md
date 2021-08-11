When designing the values of end-products, I was working from the following principles;

* Selling a batch with neither popular nor unpopular flavours should give enough profit to make 1.5 batches identical to the one sold
* Selling a batch with popular flavour should allow 2 full batches from the profit
* Selling a batch with unpopular flavour will lose money - revenue of ~ 75% of the cost of the batch

I wrote a dedicated script to be attached to all vessel objects. It fetches the values of each flavour, alcohol strength and sweetness. It also fetches the current volume of the content inside the vessel. It then performs 2 calculations -

It gets the total value (in gold pieces) of the contents of the vessel (rawValue variable)
It then divides the rawValue by the amount in the batch in ml to get the value of the batch per ml

The reason for getting the value per ml is to ensure that a batch keeps its proportional value when any amount of it is transferred to a smaller container. 

### Example:
* A batch of 5L (5000ml) is calculated to have a value of 30 gold pieces based on its sweetness and alcohol levels
* 30/5000 = 0.006 - this is the value per ml of the batch
* The player bottles this batch into 5 1L (1000ml) bottles
* 1000 x 0.006 gives 6 gold pieces - the value of each bottle

This method allows a single script to calculate values of batches of any size, then divided into small amounts, also of any size. This allows the player to make decisions like saving 2/3 of a batch to age it, while selling the rest on immediately.


## Flavour Multipliers

When selling to the market, the sales script takes the value per ml and multiplies it by the total amount in ml to get the base sale price, as noted above. It then checks the flavours present in the batch against the current market trends.
* If the batch contains a Preferred flavour, it multiplies the base price by a factor of 1.5 (+50% value)
* If it contains an Unpopular Flavour, it multiplies the price by a factor of 0.5 (-50% value)

If a batch contains both the preferred and unpopular flavour, they cancel out, resulting in a total 75% value. These multiplication amounts are subject to change based on more thorough playtesting.

## Aging

Like wine, mead improves with age. If the player allows a bottled / kegged batch to age, its value will slowly increase. When deciding whether or not to age a batch, the player must take into account changing market values. If a batch has currently unfavourable or neutral flavours, it may be the best option to age it - however, if the batch has a popular flavour, they may wish to sell before the market changes.