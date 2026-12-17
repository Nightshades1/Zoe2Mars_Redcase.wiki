The Demo version is better, it doesn't have Denuvo and it is in fact the full game with some engine features removed, as long as you have all the assets from the full version, The entire game can be played in addition to the vs mode and the extra missions that can be opened via the in-game mod panel (difficulty as well).

# Issues that may happen
* If the mod panel doesn't show up when using INS/INSERT key then the rendering hook may have failed for some reason, just restart the game using the launcher.

## Setting up ZOE2 Mars (Demo with full version data)
1. Copy everything `EXCEPT Zoe2Mars.exe` from the full version over the demo installation at `Steam\steamapps\common\ZONE OF THE ENDERS THE 2nd RUNNER MARS ANUBIS ZONE OF THE ENDERS MARS ORANGE CASE`.

2. Download the files at [Assets/Steam/Demo Version](https://github.com/Nightshades1/Zoe2Mars_Redcase/tree/master/Assets/Steam/Demo%20Version), copy `steam_appid.txt` to your game directory and extract `cygames pac.zip` in your game directory (Right click -> extract here). 

3. Move the original `STAGE.DAT` from the `ZOE2` folder inside the `backup` folder before using `StageDec`.

4. Go to your game folder -> `Tool\StageDec` and run `Extract.bat`

5. Start the game with `Zoe2Mars_Redcase_Launcher.exe`

## Setting up ZOE2 Mars (Full Version)
1. Download the `steam_appid.txt` file at [Assets/Steam/Full Version](https://github.com/Nightshades1/Zoe2Mars_Redcase/tree/master/Assets/Steam/Full%20Version), copy it to your game directory.

2. Move the original `STAGE.DAT` from the `ZOE2` folder inside the `backup` folder before using `StageDec`.
3. Go to your game folder -> `Tool\StageDec` and run `Extract.bat`
4. Start the game with `Zoe2Mars_Redcase_Launcher.exe`

### Using the Mod Panel
Most features have a tooltip about what it does, just hover the (?).
* Ins/Insert key to open/hide the panel.
* If you want to intercept the cygames files, such as extracting only the files of your language as they are readt by the game, you can do so by enabling the option in the mod panel -> Settings.</br>

Alternatively you can extract all cygames pack by using https://github.com/Surihix/CyArchiveTool then move all the cygames .pac elsewhere, the game will then load the files from the game directory instead of the .pac, you can also see the change at runtime if you reload the stage/menu in question.

## Setting up Zoe2 Special Edition (PS2)
Games data aren't provided, only the patched .elf and empty folders are, you will need to download The full game of the 2nd runner European (SpecialEdition) SLES_51113.</br>
</br>

1. I recommend to open `PCSX2` -> `Tool` -> `Open Data Directory` and extract your game `.iso` in the PCSX2 `games` folder, you can delete the original `.elf` and `system.cnf`.

2. Download the [ps2_patches.zip](https://github.com/Nightshades1/Zoe2Mars_Redcase/tree/master/Assets/PS2) then Extract the `patches` folder inside your PCSX2 `Data Directory`.

3. Download StageDec, See [StageDec - STAGE.DAT Extraction/Build Tool](https://github.com/Nightshades1/Zoe2Mars_Redcase/wiki/StageDec-%E2%80%90-STAGE.DAT-Extraction-Build-Tool), Decrypt the `STAGE.DAT` (See Bellow on how to use) and copy it to your ZOE2 directory.</br>

### Configuring the game / Testing your changes
1. The .elf of both games have been patched so that it load the files from the game directory</br>
be sure that in `PCSX2`->`Settings` the `Enable Host Filesystem` is ticked.

2. Right click on the game -> `Properties` -> `Patches` and tick `Loose stage files (host:)` that will allow you to play the entire game with the "stage" folder.

3. Still in the properties, go to `Debug` -> in the `Import Symbols` add the one found in the game folder named `globals.sym`.

If everything is fine, you booted the game just fine, Now you can open the PCSX2 Debugger,</br>
when you click on the `Globals` tab, the `Globals.sym` will reveal some Variables that i added.</br>
</br>
In the `Globals` window, simply set the value of `LoadRequest` to `4113` the game will reload the stage and re-initialize the data.</br>

For extra-mission or versus mode, manually restart the level, due to how the game load the dependencies, the `4113` flags will crash the game</br>
</br>
Do not reload the stage during a FMV or the game thread will be locked.
