StageDec Is included and can be downloaded from the latest mod [releases](https://github.com/Nightshades1/Zoe2Mars_Redcase/releases).
Every batch files are included for an immediate use and will fit all purpose except if u want to test some hash(es), The CLI have his own example/help, single Backward slashes also work, You won't have any real use in invoking the CLI yourself except if you want to 
# USAGE EXAMPLE
```
stage:
  extract -> StageDec.exe stage -e -p "C:/games/zoe2/ZOE2/backup/STAGE.DAT"
  build   -> StageDec.exe stage -b

hash:
  hash a string          -> StageDec.exe hash -s jeh_def.mdz
  hash a list of strings -> StageDec.exe hash -l <path>/MyList.txt
```
## Extracting STAGE.DAT (PC)
1. Move the original `STAGE.DAT` from the ZOE2 folder to the `ZOE2/backup` it has to be done once.
2. (PC) -> `Tool->StageDec->Extract.bat` or `Extract_PS2.bat`

## Extracting STAGE.DAT (PS2)
2. copy/paste `StageDec.exe` and the `strlist.txt` In your game folder at `C:\Users\<Your Username>\Documents\PCSX2\zoe2_special_edition`.
2. Run 

## Building a new STAGE.DAT (PS2 Only)
The STAGE.DAT is only required for the looseless loader patch for the audio soundpaks, You are still required to handle the "data.cnf" file listing, The new "STAGE.DAT" will be placed automatically in the "ZOE2" folder.</br>

1. The recommended way is to **<u>MANUALLY</u>** <u>organize your files within a STAGE</u> based on the `data.cnf` file within each stage as the game load and initialize the files based in their order, For example attempting to load a .mdz before a .tex, the game engine may run into dependencies issue and directly crash, .hzt (HazardTree) and .hz2 follow a similar concept.