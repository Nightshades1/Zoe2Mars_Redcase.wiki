The Demo version is better, it doesn't have Denuvo and it is in fact the full game with some engine features removed, as long as you have all the assets from the full version, The entire game can be played in addition to the vs mode and the extra missions that can be opened via the in-game mod panel (difficulty as well).

1. Copy your installation from the full version over your demo installation at `Steam\steamapps\common\ZONE OF THE ENDERS THE 2nd RUNNER MARS ANUBIS ZONE OF THE ENDERS MARS ORANGE CASE`.

2. Download the files at [Assets/Steam/Demo Version](https://github.com/Nightshades1/Zoe2Mars_Redcase/tree/master/Assets/Steam/Demo%20Version) and copy `Zoe2Mars.exe`,`steam_appid.txt` to your game directory, The .exe has been patched to disable all STAGE.DAT decryption, allowing you to start the game directly with IDA if wanted.

3. (Skip if not the demo version) Extract `cygames pac.zip` in your game directory.

4. Create a `Backup` folder and copy/paste the original `STAGE.DAT` inside the `Backup` folder before using `StageDec`, See [StageDec - STAGE.DAT Extraction/Build Tool](https://github.com/Nightshades1/Zoe2Mars_Redcase/wiki/StageDec-%E2%80%90-STAGE.DAT-Extraction-Build-Tool).

5. Once you have extracted all files from the original `STAGE.DAT` by using StageDec, you will have the decrypted one output where StageDec is located, batch files (.bat) are provided for a direct use relative to the game folder.

6. The full version executable require the re-encryption of the header when building the STAGE.DAT,
It is highly advised to run `Build_And_Copy(DataCnf).bat` or `Build_And_Copy(DataCnf)_DemoVersion` if using the demo version, The files will be added in the order as they were interlinked during the compilation of the game/scan of the scripts otherwise you will run into collision issues on Deimos (due to .hz2).

### Using the Mod Panel
Most features have a tooltip about what it does, just hover the (?).
* Ins/Insert key to open/hide the panel.
* If you want to intercept the cygames files, such as extracting only the files of your language as they are readt by the game, you can do so by enabling the option in the mod panel -> Settings.</br>

Alternatively you can extract all cygames pack by using https://github.com/Surihix/CyArchiveTool then move all the cygames .pac elsewhere, the game will then load the files from the game directory instead of the .pac, you can also see the change at runtime if you reload the stage/menu in question.

# Setting up Zoe2 (Demo) and Special Edition (PS2)
Games data aren't provided, only the patched .elf and empty folders are, you will need to download the ps2 demo of the 2nd runner, or the full game of the 2nd runner (SpecialEdition).</br>
</br>
The demo version is recommended since it has debug features quite helping.

1. I recommend to open `PCSX2` -> `Tool` -> `Open Data Directory` and extract your game `.iso` in the PCSX2 `games` folder, you can delete the original `.elf` and `system.cnf`.

2. Download the [ps2_patches.zip](https://github.com/Nightshades1/Zoe2Mars_Redcase/tree/master/Assets/PS2) then Extract the `patches` folder inside your PCSX2 `Data Directory`.

3. Download StageDec, See [StageDec - STAGE.DAT Extraction/Build Tool](https://github.com/Nightshades1/Zoe2Mars_Redcase/wiki/StageDec-%E2%80%90-STAGE.DAT-Extraction-Build-Tool), Decrypt the `STAGE.DAT` (See Bellow on how to use) and copy it to your ZOE2 directory.</br>

### Configuring the game / Testing your changes
Note: To enable the debug menu, set the `DebugFlag` to 1 inside the `Debugger`->`Globals`, open the pause menu in-game and press L1.</br>
1. The .elf of both games have been patched so that it load the files from the game directory,</br>
be sure that in `PCSX2`->`Settings` the `Enable Host Filesystem` is ticked.

2. This must be done on both games, Right click -> `Properties` -> `Patches` and tick `Disable Decryption` that will allow you to play with a fully decrypted STAGE.DAT.

3. Still in the properties, go to `Debug` -> in the `Import Symbols` add the one found in the game folder named `globals.sym`.

If everything is fine, you booted the game with a fully decrypted `STAGE.DAT`, Now you can open the PCSX2 Debugger, </br>
when you click on the `Globals` tab, the `globals.sym` will reveal some Variables that i added.</br>
</br>
You can replace the `STAGE.DAT` at runtime but `be sure that you aren't adding or removing bytes or the game will crash`, In the `Globals` window, simply set the value of `LoadRequest` to `4113` the game will reload the stage and re-initialize the data.</br>
</br>
Do not reload the stage during a FMV or the game thread will be locked.
