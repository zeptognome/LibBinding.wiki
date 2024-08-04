Welcome to the LibBinding wiki!

LibBinding provides a few useful functions for determining an item's binding scope.

Currently, several Blizzard APIs are missing or broken in the C_Item namespace that make addons rely on tooltip scanning to get an accurate resultant binding. With the advent of the new Warband bank, new Blizzard API calls have finally allow for distinguishing between Soulbound and Account Bound items.


To use, attach the library to your code with LibStub
```
local libBinding = LibStub:GetLibrary("LibBinding")
```

## Function Types
* [Simple Boolean](https://github.com/zeptognome/LibBinding/wiki/Simple-Boolean)
* [Compound Boolean](https://github.com/zeptognome/LibBinding/wiki/Compound-Boolean)
* [Single value](https://github.com/zeptognome/LibBinding/wiki/Single-value)

## Advanced Usage
* [Advanced Usage Notes](https://github.com/zeptognome/LibBinding/wiki/Advanced-usage)

## FAQ

> Why are you not using ``` C_Bank.IsItemAllowedInBankType ``` when determining soulbound?

I would, but it is currently broken and always returns `false` as of build 55939

