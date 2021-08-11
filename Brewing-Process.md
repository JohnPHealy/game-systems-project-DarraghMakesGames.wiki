## Design & Balance

Brewing - the process of turning raw ingredients into a finished batch of mead - is the core game loop of Meddyglyn. This process is fairly simple. To brew, the player must:

* Select ingredients to add
* Purchase those ingredients
* Combine them in a fermentation vessel

Once this is complete, the process of fermentation is automatic (if the player has added yeast). This process converts sugars (denoted in-game by the "sweetness" value) into an alcohol value (%ABV, or alcohol per volume).

To maximise profits, the player should remain cognizant of the game's changing **"Market Values"**. These consist of 4 changing variables.

* Sweetness - whether buyers currently prefer mead of high, average, or low sweetness
* Strength - whether buyers currently prefer mead of high, average, or low alcohol percentage
* Preferred Flavour - one of the game's 6 flavours. If the current Preferred Flavour is included, the brew is worth more money!
* Unpopular Flavour - antithetical to the preferred flavour. If it is included, the brew's value is decreased.

### Ingredients & Flavours

The primary ingredients of mead are honey, water & yeast. This is the minimum for a brew. The player may also choose to add one of the 8 ingredients (4 fruits, 4 spices) to add new flavours. The possible flavours are:

* Citrus
* Tart
* Sour
* Woody
* Peppery
* Bitter

The ingredients and what flavours they impart are:

Fruits:
* Orange (Citrus++)
* Apple (Tart++)
* Lemon (Citrus+, Sour+)
* Cranberries (Tart+, Sour+)

Spices:
* Cinnamon (Woody++)
* Ginger (Peppery++)
* Clove (Bitter+, Peppery+)
* Mace (Bitter+, Woody+)


## Technical Implementation

All of the brewing calculations are done through the **VesselManager** script, attached to each vessel prefab. When interacted with, a vessel with first check the player's hand (child of the CarriedObject empty). If the player is carrying an object with the tag "Ingredient", the vessel will then check the **IngredientValues** class. If there is room in the vessel (checks the "amount" ariable of the ingredient against the "capacityRemaining value of the vessel), it will then add the ingredient being carried to itself, and the carried ingredient is destroyed.

The VesselManager script dynamically calculates the relative strength of individual ingredients. It does this by getting the value of every given flavour as a percentage of the total contents of the vessel. As such, the same script can be used on brewing vessels of any size - strength of flavours are always proportional to the size of the batch. For example, in a small (5L) batch, 1 orange will add enough citrus flavour to bring the citrus strength to "Average". On a larger batch of 15L, three times as many oranges must be added to achieve the same citrus flavour strength.