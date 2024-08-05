## Performance
As `bindType` as returned by `C_Item.GetIteminfo` is not necessarily cached, performance sensitive authors can supply
LibBinding with a value to be used in calculations. Otherwise, the library will request it requiring a async callback it is not already cached.

## Localization
`GetItemBinding` returns an Enum for your localization needs. 
```lua
--@enum BindingType
LibBinding.BindingType = {
  NONE = 0,
  SOULBOUND = 1,
  BOE = 2,
  BOU = 3,
  QUEST = 4,
  NOBANK = 5,
  UNKNOWN = 6,
  ACCOUNT = 7,
  BNET = 8,
  WUE = 9,
}
```

Free free to use the Enum, the supplied string Enum, 
```lua
---@enum BindingString
LibBinding.BindingString = {
 [LibBinding.BindingType.NONE] = "None",
 [LibBinding.BindingType.ACCOUNT] = "Warbound",
 [LibBinding.BindingType.SOULBOUND] = "Soulbound",
 [LibBinding.BindingType.QUEST] = "Quest",
 [LibBinding.BindingType.BOE] = "BoE",
 [LibBinding.BindingType.BOU] = "BoU",
 [LibBinding.BindingType.WUE] = "WuE",
 [LibBinding.BindingType.NOBANK] = "NoBank",
 [LibBinding.BindingType.UNKNOWN] = "Unknown",
}
```
or your own map to Blizzard's localized globals as appropriate
```lua
---@enum GlobalString
LibBinding.GlobalString = {
  [LibBinding.BindingType.NONE] = "",
  [LibBinding.BindingType.SOULBOUND] = ITEM_SOULBOUND,
  [LibBinding.BindingType.BOE] = ITEM_BIND_ON_EQUIP,
  [LibBinding.BindingType.BOU] = ITEM_BIND_ON_USE,
  [LibBinding.BindingType.QUEST] = ITEM_BIND_QUEST,
  [LibBinding.BindingType.NOBANK] = ERROR_CAPS,
  [LibBinding.BindingType.UNKNOWN] = ERROR_CAPS,
  [LibBinding.BindingType.ACCOUNT] = ITEM_ACCOUNTBOUND,
  [LibBinding.BindingType.BNET] = ITEM_BNETACCOUNTBOUND,
  [LibBinding.BindingType.WUE] = ITEM_ACCOUNTBOUND_UNTIL_EQUIP,
}
```