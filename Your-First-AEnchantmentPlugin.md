This tutorial will assume that you have knowledge of setting up external jars and have a basic knowledge of Java.
## The Main Class
The first thing we are going to to with the main class is make sure that it extends AEnchantmentPlugin, like so:
`public class AllosEnchantmentPackDemo extends AEnchantmentPlugin{`
This will work the same as a normal JavaPlugin but has a few extra steps.
Now we need to make an AEnchantment, you can do this in the `onEnable()` method of your plugin.
To make an AEnchantment we can do the following: to see what all the variables mean see [Objects](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki/Objects).
