This page will guide you through the process of installing Fabric, which is the mod loader required for the server.

## Fabric Loader
1. **Make sure all instances of Minecraft and Minecraft Launchers are closed.**
2. Go to https://fabricmc.net/use/installer/.
3. Download the installer (either the EXE or Universal JAR, doesn't matter).

![image](https://github.com/user-attachments/assets/9e8bfabf-bcb7-4993-aa4b-933a1ef50f59)

4. Double-click to open it.
5. Make sure you're on the `Client` tab, select `1.21.4` in the Minecraft Version, and `0.16.12` for Fabric Loader version. Leave everything else default.
6. Tick "Create profile" and click Install.

![image](https://github.com/user-attachments/assets/804b2799-4826-4990-8c5e-4c468609119f)

## Mods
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

![image](https://github.com/user-attachments/assets/adf1d310-38a0-405e-a5a0-7bd50f955bed)

6. At the bottom, click on `More Options`.
7. Under JVM Arguments, change `-Xmx2G` to a higher value, where `2` is the amount of RAM in GBs you'll be allocating to Minecraft. **Note: Make sure to not allocate all of your RAM. You will likely need around 6GB to run properly due to the amount of mods. If you have spare RAM, give it more. The example image shows 32GB, I have 128GB so I can spare that.**

![image](https://github.com/user-attachments/assets/a3e915f8-b7bc-44fc-a9c7-405411f57115)