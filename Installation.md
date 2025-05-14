This page will guide you through the process of installing Fabric, which is the mod loader required for the server.

## Installing Fabric Loader
1. **Make sure all instances of Minecraft and Minecraft Launchers are closed.**
2. Go to https://fabricmc.net/use/installer/.
3. Download the installer (either the EXE or Universal JAR, doesn't matter).

![image](https://github.com/user-attachments/assets/9e8bfabf-bcb7-4993-aa4b-933a1ef50f59)

4. Double-click to open it.
5. Make sure you're on the `Client` tab, select `1.21.4` in the Minecraft Version, and `0.16.14` for Fabric Loader version. Leave everything else default.
6. Tick "Create profile" and click Install.

![image](https://github.com/user-attachments/assets/3be67841-0424-4cf9-8bd2-852389684aac)


## Installing Mods
1. Open your mods folder. This is usually located at `C:/Windows/Users/<your user>/AppData/Roaming/.Minecraft`. If it isn't, locate wherever you usually put mods.
2. If there's already folders called `config` or `mods`, delete all the items inside of them, but not the folder itself.
3. Download the Modpack from https://minecraft.harvle.co/the-plebs/modpack.zip.
4. Unzip the download and place all of the files into the `mods` folder.

![image](https://github.com/user-attachments/assets/53d5a331-b3d7-4865-9aa3-db9200d25d7f)

## Adding RAM to Minecraft
As this server has quite a few mods, it's recommended to increase your Minecraft version's RAM for best performance. To do this:

1. Open the launcher.
2. Select Java Edition.
3. Along the top, click `Installations`.
4. Find the new installation that's just been created in this process.
5. Hover over it, click on the `...` on the right, and select `Edit`.

![image](https://github.com/user-attachments/assets/6e7fa7b5-af00-4dff-964f-31eebe627508)

6. At the bottom, click on `More Options`.
7. Under JVM Arguments, change `-Xmx2G` to a higher value, where `2` is the amount of RAM in GBs you'll be allocating to Minecraft. **Note: Make sure to not allocate all of your RAM. You will likely need around 6GB to run properly due to the amount of mods. If you have spare RAM, give it more. The example image shows 32GB, I have 128GB so I can spare that.**

![image](https://github.com/user-attachments/assets/941351c6-47c7-4bfe-b757-43d1685061d4)


## Updating Fabric Loader Version
Sometimes when we update the modpack, you will need to update your Fabric Loader Version to work with the new mod versions. To do this in the normal Minecraft Launcher:

1. Ensure Minecraft and the Minecraft Launcher are closed.
2. Open the Fabric Installer (see [[Installing Fabric Loader|Installation#Installing-Fabric-Loader]] on how to obtain this).
3. Select the correct version information. The Minecraft Version should be `1.21.4` and the Loader Version should be `0.16.14`.
4. Install that version. Selecting "Create Profile" is optional, you can if you want.
5. Open the Minecraft Launcher.
6. Select Java Edition.
7. Along the top, click `Installations`.
8. Find the new installation that you use for our server.
9. Hover over it, click on the `...` on the right, and select `Edit`.

![image](https://github.com/user-attachments/assets/469b5c73-438b-4c88-90bc-29c147885d90)

10. In the Version dropdown, select the one called `release fabric-loader-0.16.14-1.21.4`.

![image](https://github.com/user-attachments/assets/3d0a6692-d2f3-4401-ad79-6569e2bd5601)


11. Click Save, and you're done.

## Updating Mods
Whenever we update our modpack, it's best to completely remove all mods and re-download the whole pack. To do this:

1. Open your mods folder for this server's installation. This is usually located at `C:/Windows/Users/<your user>/AppData/Roaming/.Minecraft`. If it isn't, locate wherever you put mods for our server.
2. Locate the `mods` folder, go into it and delete every file inside of it.
3. Download the Modpack from https://minecraft.harvle.co/the-plebs/modpack.zip.
4. Unzip the download and place all of the files into the `mods` folder.