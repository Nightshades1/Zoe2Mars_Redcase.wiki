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

# STAGE MODIFICATIONS
## Extracting STAGE.DAT
Head over your game installation, `Tool->StageDec->Extract.bat`, the original decrypted `STAGE.DAT` will be output in StageDec folder.

## Building a new STAGE.DAT
Depending on the Demo (suffixed with _DemoVersion) or Full Version, you will need to run the appropriate .bat due to the full version requiring the encryption of the header.

1. `Build_And_Copy(DataCnf).bat` is the recommended way to **<u>MANUALLY</u>** <u>organize your files within a STAGE</u> based on the `data.cnf` file within each stage as the game load and initialize the files based in their order, For example attempting to load a .mdz before a .tex, the game engine may run into dependencies issue and directly crash, .hzt (HazardTree) and .hz2 follow a similar concept.

## Continuous Testing against a specific file or a complete stage
If you have a fast SSD you may be tempted to use the automatic grouping of files based on the layout of the folders by running `Build_And_Copy(Auto).bat` however you must not add any bytes or remove any bytes, writing over 600MB every times will reduce the lifespan of your SSD.

A good trick with the mod is the ability to open the STAGE.DAT and apply modification to it as the game run.
This example will assume that you are using the automatic method of grouping files based on your folder layout and will use `ca02` Stage with the full version of the game.
1. Already having the `STAGE.DAT` extracted and the `stage` folder ready, run `Build_And_Copy(Auto - Verbose).bat` We want the verbose log generated after the build of our STAGE.DAT to know where the files are located inside our `STAGE.DAT` also we want to use the automatic files grouping as we don't care of collision issues in Deimos and are focused on quickly testing the file format (or attempting to figure out what it does), `010 Editor` will be used for the example.

2. Open the generated `BuildLog.txt`, i want to modify `ardjet.mts` (remember we are modifying it inside the `ca02` stage) for my case the file offset is `0A0EFE00` and the file size is `1136` bytes, Open the `STAGE.DAT inside your game folder at ZOE2/STAGE.DAT` with `010 Editor`

3. `CTRL+G` and choose `Byte` then copy/paste the OFFSET of ardjet.mts obtained from the BuildLog.txt, if you did choose Decimal instead of Hex, you can append a "h" so that it is treated as hex, then press enter or the blue arrow to go to the address.

4. use CTRL+SHIFT+A or right click on the BYTE you are at then the SELECT RANGE toolbar will open, enter the size of the file as seen in the log, in decimal and press enter.

5. Press CTRL+F2 to create a bookmark, additionally you can change the color of the bookmark, this is your file "isolated" so that you can easily modify the content without adding or removing any bytes.

***
6. I decided to set all bytes to 0 after the initial 44 bytes of the file the without removing the `ardjet.mtl` reference. 

I selected all bytes then `Edit->Insert/Overwrite->Overwrite Bytes`, saved the modification with CTRL+S.
<img width="80%" height="80%" alt="image" src="https://github.com/user-attachments/assets/441d9dbc-88f9-4cf7-840a-af9bb8ada414" />

***
7. Inside the Game, Open the mod panel with the `Ins/Insert` key and click on `Restart Stage` to reload all resident resources and the stage data in question, the result of the experience (See Image)

Basically Ardjet MoTion Sequence List was modified so bad that she went passive after her initial skill (wisp) since there is no pointer to fetch the data about her bones (making the animation frame), she's flying with a "V" pose, However you can still trigger some of her skill if you push her with the grab or damage her, since behind it there is a massive amount of AI thinking driven by the script and implemented in the engine to handle the logic of her coat, the missiles etc, But yeah she will stay in V pose 😂 </br>
<img width="80%" height="80%" alt="image" src="https://github.com/user-attachments/assets/ef7115d9-7aae-46d8-827a-17799a66b542" />




