# Core
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This page is dedicated to explaining what is in the core package of the AllosEnchantmentAPI library.

## AEnchantments
The AEnchantment class will probably be the most commonly accessed class file from this API. The AEnchantment class is not only the base object that you will be using to create your custom enchantments, but also has many helpful static methods in it as well.

`public AEnchantment(String globalID, String STORAGE_NAME, String displayName, Material[] safeMaterials, int safeLevel, AEnchantmentConflictPool conflicts, String permission, float baseEffectOdds, float enchantmentTableWeight, AEnchantmentPlugin host)`

That is the constructor for an AEnchantment