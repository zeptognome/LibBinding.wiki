The `GetItemBinding(itemLocation)` function returns the single resultant binding scope as would be displayed by the tooltip

The expected return values are:
* 0 - "None"
* 1 - "Soulbound"
* 2 - "Boe"
* 3 - "Bou"
* 4 - "Quest"
* 7 - "Warbound"
* 9 - "WuE"


The unexpected returns are 
* 5 - "NoBank" - This shouldn't happen as all non-soulbound items are currently allow in the warband bank, but given the current broken api state, it's included
* 6 - "Unused" - This shouldn't happen unless new binding scopes are introduced in the future. BindOnGuild anyone?
* 8 - "BNet" - BnetAccountbound items were merged into type 7