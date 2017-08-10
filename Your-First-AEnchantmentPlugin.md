# Your First AEnchantmentPlugin
[Home](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki)

This tutorial will assume that you have knowledge of setting up external jars and have a basic knowledge of Java.
## The Main Class
The first thing we are going to to with the main class is make sure that it extends AEnchantmentPlugin, like so:

`public class TutorialPlugin extends AEnchantmentPlugin{`

This will work the same as a normal JavaPlugin but has a few extra steps.

Now we need to make an AEnchantment, you can do this in the `onEnable()` method of your plugin.

To make an AEnchantment we can do the following: 

`AEnchantment tutorial = new AEnchantment("tutorial", "TUTORIAL", "Tutorial", new Material[]{Material.IRON_SWORD, Material.DIAMOND_SWORD}, 5, new AEnchantmentConflictPool(), "tutorialplugin.interact.tutorial", 0.05f, 0.75f, this);`

*To see what all the variables mean see [Core](https://github.com/Allogeneous/AllosEnchantmentAPI/wiki/Core).

Now that we have created a new AEnchantment, we need to do a couple things with it. First of which is:

`getLocalAEnchantments().add(tutorial);`

And now:

`AEnchantment.registerAEnchantments(this);`

*Note that it is important to only call this method **AFTER** you create all your AEnchantments!

## The Events Class
Events are handled the same way as they would be with any plugin. For the sake of this demonstration, I will keep this short and simple. Lets make an event where if the player damages an entity with a sword with the tutorial AEnchantment, it sends the player a message.

All the basic stuff:

`@EventHandeler`

`public void onEntityDamage(EntityDamageByEntityEvent e){`

`if(e.getDamager() instanceof Player){`

`Player d = (Player) e.getDamager();`		
	
Now comes the new part:

`AEnchantment tutorial = AEnchantment.fromGlobalID("TutorialPlugin.toturial");`

*Note that it might be better to pass the tutorial object that we created to this listener class but this is just a quick tutorial.

Now we can do:

`if(tutorial.canUsePermission(d, d.getItemInHand())){`

`d.sendMessage("hit");`

`}`

`}`

`}`

Now make sure to register your event listener and you should be good to go!
 



