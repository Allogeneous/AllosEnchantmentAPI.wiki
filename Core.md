# Core
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This page is dedicated to explaining what is in the core package of the AllosEnchantmentAPI library.

## AEnchantments
The AEnchantment class will probably be the most commonly accessed class file from this API. The AEnchantment class is not only the base object that you will be using to create your custom enchantments, but also has many helpful static methods in it as well.

The AEnchantment class allows you to:
* Create AEnchantment objects
* Check AEnchantment use permissions
* Check AEnchantment safe materials
* Compare AEnchantment table weights
* Check an AEnchantment's display name.
* Retrieve an AEnchantment from a STORAGE_NAME or globalID
* Check if an item has an AEnchantment
* Get an AEnchantment level
* Check if an item is enchanted with AEnchantments
* Get the lore line on the item the AEnchantment is stored
* Add safe and unsafe AEnchantments
* Remove AEnchantments
* Register AEnchantment plugins
* Retrieve globalID and storage name lists
* Register the AEnchantments from an AEnchantmentPlugins
* View all registered AEnchantments

### AEnchantment Variable Explanation
This is part of the AEnchantment constructor:

`AEnchantment(String globalID, String STORAGE_NAME, String displayName, Material[] safeMaterials, int safeLevel, AEnchantmentConflictPool conflicts, String permission, float baseEffectOdds, float enchantmentTableWeight, AEnchantmentPlugin host)` 

String globalID - this is how the API will tell your AEnchantments apart, if it is not unique, it will be made unique automatically. Note: you should **NEVER** change your globalID once you release your plugin.

String STORAGE_NAME - this is used as a shortcut to your globalID and can be changed. Note: it doesn't have to be in all caps, but it should be.

String displayName - this is what will show up when you hover your mouse over an item and view the AEnchantments. This can be changed as well.

Material[] safeMaterials - this is a list of Materials that are "compatible" with the AEnchantment. For example, you might only want to have the AEnchantment Table have a chance of applying a specific AEnchantment if the item Material is a diamond sword.

in safeLevel - this is the maximum level of your AEnchantment that the AEnchantment Table will every try to apply to an item.

AEnchantmentConflictPool conflicts - a list of AEnchantments that the AEnchantment table will never apply together.

String permission - the permission a player needs to interact with the given AEnchantment

float enchantmentTableWeight - the likelihood of an AEnchantment being applied from the AEnchantmet Table, the higher the better.

AEnchantmentPlugin host - the AEnchantmentPlugin  that registered the AEnchantment.

## AEnchantmentConfigData
Simply where all the data from the AllosEnchantmentAPI config file is stored. Developers can access this data, but not modify it.

## AEnchantmentPlugin 
Instead of extending a JavaPlugin when writing your AEnchantmentPlugin you will extend from an AEnchantmentPlugin. The AEnchantment plugin lets your determine whether or not the API will auto generate globalIDs for your plugin or not. Note that all created AEnchantments must be added to the AEnchantmentPlugin's local AEnchantmentList using the `getLocalAEnchantments()` method.

## AllosEnchantsMain
This is the main class of the API the only things stored in here of any use to developers are the command tag and the reload method.
