# Minecraft Beta 1.7.3

The last and most stable version of Minecraft before the Adventure Update. No hunger, sprinting, villages, potions, enchantments, etc.

**List of mods**

Mod | Client (SSP) | Server (SMP) | Both Required*
--- | --- | --- | ---
[Booster](#booster) | Yes | Yes | No
[Bypass Block Activation](#bypass-block-activation) | Yes | No | Yes
[Custom Sound Fix](#custom-sound-fix) | Yes | N/A | N/A
[Debug Chest](#debug-chest) | Yes | No | No
[Fence Jump Fix](#fence-jump-fix) | Yes | Yes | No
[Fire Spread](#fire-spread) | Yes | Yes | No
[Food Stacks](#food-stacks) | Yes | Yes | No
[Login Fix](#login-fix) | Yes | Yes | Yes
[No Blockhitdelay](#no-blockhitdelay) | Yes | N/A | N/A
[No Container Labels](#no-container-labels) | Yes | N/A | N/A
[No Tall Grass](#no-tall-grass) | Yes | Yes | No
[Ravines](#ravines) | Yes | Yes | No
[Skin Fix](#skin-fix) | Yes | N/A | N/A
[Spring Propagation Fix](#spring-propagation-fix) | Yes | Yes | No
[Tool Fix](#tool-fix) | Yes | No | Yes
[Water Lift](#water-lift) | Yes | Yes | No
[Winter Mode](#winter-mode) | Yes | Yes | No

*Mod needs to be installed on both the client and server to work in SMP.

## Booster

Reverts the fix from Beta 1.5 that removed the minecart booster glitch. Booster Rails can still be used if desired.

**Screenshots**

![Minecart Booster](http://i.imgur.com/Qx45MTw.png)

## Bypass Block Activation

Backports "The player can now place blocks, such as redstone dust or levers, on interactable blocks while sneaking." from Release 1.4.6.

Sneaking while right clicking a block will allow you to place things on it without bringing up the GUI, like in newer versions of Minecraft.

*TODO add server version*

**Screenshots**

![BBA](http://i.imgur.com/JpqjSBj.png)

## Custom Sound Fix

Prevents sounds from being downloaded at every launch. This allows you to overwrite Minecraft's sounds with custom ones, such as the old door sounds.

You must have sounds already present (a complete `resources` folder in your gameDir) before you install this mod, or the game will hang.

If you uninstall this mod or switch to an unmodified jar file, Minecraft will overwrite sound files again, including any custom ones you've installed.

## Debug Chest

Restores debug code from Beta 1.6 Test Build 3 that spawns chests with (almost) every item at spawn.

*TODO add server version*

**Screenshots**

![Debug Chest](http://i.imgur.com/IugvhKo.png)

## Fence Jump Fix

Fixes mobs trying (and failing) to jump over fences. This was commonly seen with animals constantly jumping and/or stuttering near a fence.

## Fire Spread

Reverts "Severely nerfed fire so it spread slower, and doesn't spread infinitely" from Beta 1.6.

Makes fire spread faster and infinitely, like in old versions of Minecraft.

**Screenshots**

![Fire Spread](http://i.imgur.com/ccpr69z.png)

## Food Stacks

Backports "Food is now stackable" from Beta 1.8.

Food items (except for Cake) can be stacked to 64. Consuming food when your health is full no longer wastes the item.

*FIXME cookies don't stack to 64, mushroom stew is stackable when it shouldn't be*

**Screenshots**

![Food Stacks](http://i.imgur.com/tbzCPPk.png)

## Login Fix

Name authentication (`online-mode=true`) no longer works in older versions of Minecraft because Mojang's servers have changed. This mod fixes that by simply using `session.minecraft.net` instead of `minecraft.net`.

Without the mod, trying to connect to an online mode server would disconnect the client with an error message, even if the client was properly authenticated via the launcher. With the mod, as long as both the client and server are patched, online mode will work.

**Screenshots**

![Login Fix 1](http://i.imgur.com/gWAjt5N.png)  
Without the mod, trying to connect to an online-mode server won't work, even if you have a valid sessionId.

![Login Fix 2](http://i.imgur.com/ZW91vCb.png)  
With the mod, server stops offline/unpatched/spoofed clients from joining, and lets valid users join (as intended). Client can still join offline servers if needed.

## No Blockhitdelay

Also known as "Click Mining Fix Fix".

For some reason, the client forces a delay before breaking blocks in multiplayer. This mod removes that delay, allowing you to mine faster, like in singleplayer.

## No Container Labels

Removes the hardcoded gray text on the GUI for chests, furnaces, inventory, etc. Primarily for use with texture packs.

*TODO remove text in achievement window too*

**Screenshots**

![NCL 2](http://i.imgur.com/TNfv08p.png)  
With the mod, the "Large chest" and "Inventory" labels are removed. 

## No Tall Grass

Reverts "Added tall grass in some biomes" and "Seeds are now found in tall grass, using a hoe on the ground no longer works" from Beta 1.6.

Tall grass (including ferns and dead shrubs) will no longer spawn in new worlds or in newly generated chunks, and any existing tall grass will vanish when chunks update. Bonemeal can still be used to spawn flowers.

Seeds are harvested using a Hoe on a Grass Block, like in older versions of Minecraft.

**Screenshots**

![No Tall Grass](http://i.imgur.com/k5i4N2c.png)

## Ravines

Backports "Added randomly generated ravines" from Beta 1.8.

Ravines now spawn underground at various height levels, like in newer versions of Minecraft. The code is identical, so they look and function the same.

**Screenshots**

![Ravines](http://i.imgur.com/iKrRUUy.png)

## Skin Fix

Changes the skin server used by the client from `s3.amazonaws.com` to `skins.minecraft.net` so you can change your skin in older versions.

*TODO fix the cape server too?*

## Spring Propagation Fix

Corrects the spread of water source blocks (springs) so that the surface of water deeper than one block will fill in correctly. [More details here.](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1283147-water-spring-propagation-fix)

**Screenshots**

![SPF](http://i.imgur.com/NbUTvPq.png)  
Left: Without the mod, water currents won't cooperate.  
Right: With the mod, it's a lot easier to create artificial ponds and lakes.

## Tool Fix

Makes axes and pickaxes effective on more blocks, like in newer versions of Minecraft.

Axes are now effective on the following:  
* Crafting Table
* Wooden Door
* Wooden Stairs
* Wooden Pressure Plate
* Fence
* Trapdoor
* Jukebox
* Pumpkin
* Jack 'o' Lantern
* Sign
* Note Block
* Ladder

Pickaxes are now effective on the following:  
* Redstone Ore
* Stone Stairs
* Iron Door
* Brick
* Furnace
* Dispenser
* Stone Pressure Plate
* Rail
* Booster Rail
* Detector Rail

*TODO add server version*

## Water Lift

Reverts "Fixed submerged boats rising very very fast" from Beta 1.6.

Brings back an old glitch where boats can climb waterfalls. Useful in certain contraptions.

**Screenshots**

![Water Lift](http://i.imgur.com/qAlALST.png)

## Winter Mode

Clamps temperature and humidity values below 50%, causing only Taiga and Tundra biomes to spawn. It is always snowing.

Old worlds will immediately begin to freeze over if they are loaded while this mod is active, so back up your saves.

Biomes are not synced in multiplayer, so there will be visual issues client-side unless both the client and server have this mod installed. It is not required however.

**Screenshots**

![Winter Mode](http://i.imgur.com/maD7vux.png)