# Objects
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This page is dedicated to explaining what is in the objects package of the AllosEnchantmentAPI library.
## AEnchanter
The AEnchanter is just a fancy class for storing the object that enchanted an item.
## AEnchantmentBook
This is an object created when a making an enchanted book with an AEnchantment.
## AEnchantmentConflictPool
This object stores and manages all AEnchantments that are flagged as conflicts. It makes sure that the AEnchantments cannot be applied to each other safely or when being enchanted on the AEnchantment Enchantment Table or Anvil.
## AEnchantmentNullifierPool
This object stores AEnchantments that are designed to remove other AEnchantments. These nullifies will remove the AEnchantment they are supposed to be nullifying by its level. For example Nullifier level 1 will set AEnchantmentToBeNullified level 2 to AEnchantmentTbeNullified level 1.
## AEnchantmentNullifier
This is a special AEnchantment that extends from the AEnchantment class, its constructor adds an AEnchantmentNullifierPool.