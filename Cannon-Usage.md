# Preparing the cannon

When you created a cannon you will get a message: "Cannon created". Now you have a fully functional cannon, but what can you do with it?
Loading The first thing would be loading a cannon, which consists of 4 steps:

## Cleaning

First you need to clean the barrel with a ramrod (default: stick). You can change this item via config file. Click the barrel until the cannon is clean enough for firing. If your cannon does not produce much soot (`sootPerGunpowder`) you don't have to clean it all the time. To disable this feature set `sootPerGunpowder: 0` and `startingSoot: 0` in you cannon design.

## Loading gunpowder

Second you have to load gunpowder. Do this by clicking the barrel with the gunpowder item (changeable in the cannon design). The more gunpowder you load, the faster the projectile will be. Note there is a maximum gunpowder which is recommended by the manufacturer. However you can overload the cannon with gunpowder to get the boost in range. But the cannon can explode when too much gunpowder is loaded.
    
TIP: If you click a loaded cannon with the thermometer (gold nugget) you get the explosion probability.
    
## Loading projectile

Next step would be loading a cannonball by right clicking with the projectile on the barrel. You have different projectiles (e.g: cobblstone, tnt, ...) in the vanilla Cannons plugin, but I recommend to [create you own cannonballs](https://github.com/Intybyte/Cannons/wiki/Projectiles).

## Pushing projectile

Final step is pushing the projectile into the barrel to fix the charge. If the this is done the cannon is ready to fire. How often the projectile needs to be pushed can be set in the cannon design via projectilePushing.

# Shooting

## Aiming

You can fire now, but we should first adjust the cannon to hit the target. Adjusting can be done manually or automatically if you look in the direction you want to fire:

- Manually aiming is done by right clicking the barrel with no item in the hand (changeable via main config). You can aim up/down and left/right. Use shift+right click to invert the aiming (e.g. Click the upper part and still aim down).
- Autoaiming can be activated by clicking the cannon with the auto aiming item (clock). When you have entered the aiming mode you can change the angle by looking in the direction and holding shift. If you don't press shift it will not change the angle.

If you stop aiming for a short time you will get an redstone lamp as impact marker (not supported by spigot). Note: The cannon has to be loaded which a projectile to get an impact marker.

## Firing

You are aiming at the target and the cannon is loaded? Firing can be done by clicking the torch on the cannon (`rightClickTrigger`), the button on the back (`redstoneTrigger`), via redstone torch underneath the barrel (`redstoneTorch`) or with redstone wiring/repeater of the back button (`restoneWireAndRepeater`). 

After activating one of these things the cannon will fire after a short time (`fuseBurnTime`). Note: You can also reload the cannon from a chest with shift+right click on the torch or use redstone autoreload (cannons design).

All the settings can be changed in the [design](https://github.com/Intybyte/Cannons/wiki/Cannon-Design) configuration.