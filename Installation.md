This page will guide you through the process of installing Fabric, which is the mod loader required for the server.

## Installing Fabric Loader
1. **Make sure all instances of Minecraft and Minecraft Launchers are closed.**
2. Go to https://fabricmc.net/use/installer/.
3. Download the installer (either the EXE or Universal JAR, doesn't matter).

![image](https://github.com/user-attachments/assets/9e8bfabf-bcb7-4993-aa4b-933a1ef50f59)

4. Double-click to open it.
5. Make sure you're on the `Client` tab, select `1.21.11` in the Minecraft Version, and `0.18.4` for Fabric Loader version. Leave everything else default.
6. Tick "Create profile" and click Install.

<img width="448" height="270" alt="image" src="https://github.com/user-attachments/assets/3abd7c49-3fff-423e-8bf8-fc2cc7cf1d4e" />

7. Open your `.minecraft` folder. This is usually located at `C:/Windows/Users/<your user>/AppData/Roaming/.Minecraft`. If it isn't, locate wherever you usually put mods.
8. Create a new folder called `The Plebs Server`. We now keep all resources separate from the main folder for configuration purposes.

<img width="729" height="269" alt="image" src="https://github.com/user-attachments/assets/0ddd1cf6-5777-447a-9eec-4e5d7525a652" />

9. Open the launcher, you should see the new installation profile in the dropdown area.
10. Along the top, click `Installations`.
11. Find the new installation that's just been created in this process.
12. Hover over it, click on the `...` on the right, and select `Edit`.

<img width="1239" height="464" alt="image" src="https://github.com/user-attachments/assets/c59cb5e6-8ea9-451d-9b26-8ff173ca35e5" />

13. Rename it to something like `The Plebs Server`.
14. Under `Game Directory`, click `Browse`.
15. Find that folder we created on Step 8 and select it.
16. Follow [[these instructions|Installation#Adding-RAM-to-Minecraft]] on how to add more RAM to Minecraft for this modpack as you will need it.
17. It should now look something like this. If it does, you're done with installing and setting up the mod loader. Yay!

<img width="454" height="652" alt="image" src="https://github.com/user-attachments/assets/f7c9ef4a-813d-4ff3-8f88-5e981448e77f" />

## Installing Mods
1. Open your `.minecraft` folder. This is usually located at `C:/Windows/Users/<your user>/AppData/Roaming/.Minecraft`. If it isn't, locate wherever you usually put mods.
2. If there's already folders called `config` or `mods`, delete all the items inside of them, but not the folder itself.
3. Download the Modpack from https://minecraft.harvle.co/the-plebs/modpack.zip.
4. Unzip the download and place all of the folders into the folder we made on step 8 of [[Installing Fabric Loader|Installation#Installing-Fabric-Loader]].
5. You should have a folder that looks like this. If it does, that's all you need to do. You're ready to play!

<img width="489" height="131" alt="image" src="https://github.com/user-attachments/assets/9dff5f76-5d17-4342-9169-9becd942e403" />

## Adding RAM to Minecraft
As this server has quite a few mods, it's recommended to increase your Minecraft version's RAM for best performance. To do this:

1. Open the launcher.
2. Select Java Edition.
3. Along the top, click `Installations`.
4. Find the new installation that's just been created in this process.
5. Hover over it, click on the `...` on the right, and select `Edit`.

<img width="1229" height="457" alt="image" src="https://github.com/user-attachments/assets/30465fe2-71dc-4867-b64b-cf384544ed52" />

6. At the bottom, click on `More Options`.
7. Under JVM Arguments, change `-Xmx2G` to a higher value, where `2` is the amount of RAM in GBs you'll be allocating to Minecraft. **Note: Make sure to not allocate all of your RAM. You will likely need around 6GB to run properly due to the amount of mods. If you have spare RAM, give it more. The example image shows 16GB, I have 128GB so I can spare that.**

<img width="437" height="656" alt="image" src="https://github.com/user-attachments/assets/5cdc22c3-4025-417b-9cf3-1adec9869b37" />

## Updating Fabric Loader Version
Sometimes when we update the modpack, you will need to update your Fabric Loader Version to work with the new mod versions. To do this in the normal Minecraft Launcher:

1. Ensure Minecraft and the Minecraft Launcher are closed.
2. Open the Fabric Installer (see steps 1-6 of [[Installing Fabric Loader|Installation#Installing-Fabric-Loader]] for help on how to do this).
3. Select the correct version information. The Minecraft Version should be `1.21.11` and the Loader Version should be `0.18.4`.
4. Install that version. Selecting "Create Profile" is optional, you can if you want.
5. Open the Minecraft Launcher.
6. Select Java Edition.
7. Along the top, click `Installations`.
8. Find the new installation that you use for our server.
9. Hover over it, click on the `...` on the right, and select `Edit`.

<img width="1219" height="452" alt="image" src="https://github.com/user-attachments/assets/fac2b461-7634-4f2e-968d-d77a58e89cd4" />

10. In the Version dropdown, select the one called `release fabric-loader-0.18.4-1.21.11`.

<img width="464" height="505" alt="image" src="https://github.com/user-attachments/assets/92f76b2c-f265-4909-aac2-397688f87ca7" />

11. Click Save, and you're done.

## Updating Mods
Whenever we update our modpack, it's best to completely remove all mods and re-download the whole pack. To do this:

1. Open your `.minecraft` folder for this server's installation. This is usually located at `C:/Windows/Users/<your user>/AppData/Roaming/.Minecraft`. If it isn't, locate wherever you put mods for our server.
2. Locate the `mods` folder, go into it and delete every file inside of it.
3. Download the Modpack from https://minecraft.harvle.co/the-plebs/modpack.zip.
4. Unzip the download and place all of the files from the `mods` folder in the zipped one, into the `mods` folder in the `The Plebs Server` folder.