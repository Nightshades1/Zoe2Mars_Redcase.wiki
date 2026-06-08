Is included and can be downloaded from the latest mod [releases](https://github.com/Nightshades1/Zoe2Mars_Redcase/releases).
You may have a look at the [Samples batch files](Samples) on how to use StageDec, in addition the CLI have his own example/help, single Backward slashes also work.
### USAGE EXAMPLE
```
stage:
  extract -> StageDec.exe stage -e -p "C:/games/zoe2/ZOE2/backup/STAGE.DAT"
  build   -> StageDec.exe stage -b

hash:
  hash a string          -> StageDec.exe hash -s jeh_def.mdz
  hash a list of strings -> StageDec.exe hash -l <path>/MyList.txt
```