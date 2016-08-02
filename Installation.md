# Client
## Minecraft launcher (1.6.61)

There are a few drawbacks to the default launcher:

- The launcher always overwrites the jar file on game launch. Can be worked around using a custom version folder and json edits (as explained below).
- Mojang's [LegacyLauncher](http://github.com/Mojang/LegacyLauncher) wrapper may conflict with some mods. Notably, edits to Minecraft.class will make the game fail to load.
- Risugami's ModLoader breaks. [Can be worked around.](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1291855-a-custom-tweaker-for-using-older-modloaders-in-the)

**Profile setup**

1. Open the launcher and create a new profile.
2. Check the box labeled "Allow use of old Beta Minecraft versions (From 2010-2011)".
3. Select `old_beta b1.7.3` under the "Use version" list.
4. Edit the profile name and game directory if desired. [It should look something like this.](http://i.imgur.com/nSDcIjx.png) Save it.
5. With your new profile selected, launch the game and let it download the files. Once it has loaded, quit the game and exit the launcher.
6. Navigate to `%appdata%\.minecraft\versions` and make a copy of the `b1.7.3` folder. Name your copy `b1.7.3m` or something similar.
7. Inside the `b1.7.3m` folder, rename `b1.7.3.jar` and `b1.7.3.json` to `b1.7.3m.jar` and `b1.7.3m.json` (or whatever you named the folder).
8. Open `b1.7.3m.json` in a text editor. 
9. At the very top of the file, change `"id": "b1.7.3",` to `"id": "b1.7.3m",`. Finally, [delete this highlighted section of code at the bottom](http://i.imgur.com/TicK1SS.png). Save the file.
9. Open the launcher once again and edit the profile we created earlier.
10. Change the version from `old_beta b1.7.3` to `old_beta b1.7.3m`. Save it.

At this point, you should be able to start the game without the launcher overwriting the jar file. Now we can move on to actually installing some mods.

**Mod installation**

1. Open `b1.7.3m.jar` from earlier in a file archiver of your choice. 7zip works fine.
2. Drag in the mod's class files, overwriting any existing ones.
3. Delete the `META-INF` folder. This is important or it won't work.
4. Start the game.

**Troubleshooting**

If the launcher's progress bar says "Downloading b1.7.3m.jar" and none of your mods are working, you did something wrong. Start over.

If your game crashes/hangs:
- You didn't delete the `META-INF` folder.
- Some of your mods are conflicting with eachother.
- You installed ModLoader without using the workaround.
- You installed a mod that conflicts with Mojang's LegacyLauncher wrapper code.

## MultiMC

You must supply your Mojang or Legacy account credentials to run any versions of Minecraft in MultiMC.

**Instance setup**

1. In the top left, click the "Create new instance" button.
2. In the New Instance window, make sure "Vanilla Minecraft" is selected.
3. Click the small button labeled "..." to bring up the Change Minecraft Version window.
4. Select the version you want and click OK.

**Mod installation**

1. Make sure the instance you want to install mods on is selected.
2. On the right-hand side of the MultiMC window, click "Edit Instance".
3. In the Edit Instance window, click "Add jar mod".
4. Select a zip file containing the class files of the mod you want to install.
5. Start the game.

# Server

## Vanilla server

Unlike the client, there is no launcher to deal with. Installation of mods is simple.

**Mod installation**

1. Open `minecraft_server.jar` in a file archiver.
2. Drag in the mod's class files, overwriting any existing ones.
3. Start the server.

Deletion of the `META-INF` folder is not necessary as the server is not digitally signed by Mojang.