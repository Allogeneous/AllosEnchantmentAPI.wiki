# Events
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This page is dedicated to explaining what is in the exceptions package of the AllosEnchantmentAPI library.
## AEnchantmentInvalidAEnchantmentException
This is throw when an AEnchantment is not valid. More specially, if the registered AEnchantment list does not contain a specific AEnchantment.
## AEnchantmentInvalidGlobalIDException
This is thrown when a globalID contains invalid characters or is already taken.
## AEnchantmentLevelException
This is thrown when an AEnchantment is enchanted with a negative level.
## AEnchantmentNameException
This is thrown when an AEnchantment has invalid characters in the name or STORAGE_NAME

* Invalid characters are: ",", ".", ":", and, " " for the globalID.
* Invalid characters are: ",", ".", and, ":" for the name and STORAGE_NAME.