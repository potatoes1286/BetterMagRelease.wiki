## If you are a mod creator,

and you wish to make your guns compatible with BetterMagRelease, simply add a file to your mod named `[config name]_BMR_[BMR type].txt`. Replace config name with whatever you like, and replace BMR type with one of the following:

1. `Eject` - Down with primary hand to release mag - Examples: AR15 platform
2. `Paddle` - Down with secondary hand while holding mag to release mag - Examples: AK platform
3. `ForegripRelease` - Down with secondary hand while holding well to release mag - Examples: MP40, Grease Gun
4. `ExtractingRounds` - Rounds must be ejected by hand, they will not be kicked out of the shotgun.

Inside the file, place each gun's item id on a new line. As an example from `default_BMR_Eject.txt`:

```
M16A1
M16A4
M4A1v2Leftie
M4A1v2Rightie
...
```

You can find the default BMR configs by downloading the mod and opening the text files, or by looking [in this repo's src folder.](https://github.com/potatoes1286/BetterMagRelease/tree/main/src/BetterMagRelease/src)

## If you are NOT a mod maker,

and you want to add some gun that doesn't have support, go to R2MM, config editor, bettermagrelease, and enable debugging. In game, spawn your gun and check the console. There will be a line such as:
`[Warning:Better Mag Release] LeeEnfieldRuined does not have a setting!`
Follow instructions above now that you have the gun's id. You can make the config file in any folder within the plugins folder of your mod folder.