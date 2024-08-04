The `GetItemBinding(itemLocation)` function returns the single resultant binding scope as would be displayed by the tooltip

The expected return values are:
* NONE - "None"
* QUEST - "Quest"
* ACCOUNT - "Warbound"
* SOULBOUND - "Soulbound"
* WUE - "WuE"
* BOE - "Boe"
* BOU - "Bou"

The unexpected returns are 
* NOBANK - This shouldn't happen as all non-soulbound items are currently allow in the warband bank, but given the current broken api state its included.
* UNKNOWN - This shouldn't happen unless new binding scopes are introduced in the future. BindOnGuild anyone?