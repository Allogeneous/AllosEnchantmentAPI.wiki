# Commands
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This page is dedicated to explaining what is in the commands package of the AllosEnchantmentAPI library.
## AEnchantCommandListener

This class contains all of the API's commands:
* /aenchants help - lists a page of all the commands
* /aenchants list <Page Number> - lists the STORAGE_NAMES of the AEnchantments (10 per page)
* /aenchants ids <Page Number> - lists the globalIDs of the AEnchantments (10 per page)
* /aenchants table - displays the AEnchantments Enchantment Table to the sender of the command
* /aenchants anvil - displays the AEnchantments Anvil to the sender of the command
* /aenchants enchant safe [AEnchantment] [Level] - enchants an item with an AEnchantment based on safe parameters
* /aenchants enchant unsafe [AEnchantment] [Level] - enchants an item with an AEnchantment and ignores safe parameters
* /aenchants disenchant [AEnchantment] - removes an AEnchantment form an item
* /aenchants makebook [AEnchantment] [Level] - creates an enchanted book with the given AEnchantment and level
* /aenchants hooks - lists all AEnchantmentPlugins currently hooked into the API
* /aenchants reload - reloads the API's config file
* /aenchants fullreload - reloads the whole server
## AEnchantmentTabCompleter
Just the autocomplete class for the command listener.

