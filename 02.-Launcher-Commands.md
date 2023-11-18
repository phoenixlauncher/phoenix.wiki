If you find yourself needing help with the launcher command for a game, check this list for the app you are using. Just replace any text enclosed in <> with the correct info and it should work! If the command you need isn't here, or if the command you find doesn't work properly, let us know and we will do our best to help you out!

### App Store/Regular Mac games

```
open -a "<App Name>"
```

or

```
open ~/Applications/<App Name>.app
```

### Steam games

Steam games are now automatically detected by Phoenix when they are in the default install location! But, on the off chance that you want to change it or need to enter it yourself, here's the format to use:

```
open steam://run/<Steam App ID>
```

You can find your game's ID by going to [SteamDB](steamdb.info) and searching for your game. The app ID will be in the leftmost column.

### Parallels

If you didn't know, Applications installed in Parallels have Mac apps that act as launchers in `~/Applications (Parallels)/<VM Name> Applications/`, so any Windows game you play via Parallels can be launched like this:

```
open ~/Applications\ (Parallels)/<VM Name>\ Applications/<Game Name>.exe.app
```

### Crossover

Crossover apps create launchers which are located at `~/Applications/CrossOver` so they can be launched like this:

```
open ~/Applications/CrossOver/<Game Name>.app
```

In some cases, the launcher may be stored inside a folder with the name of the bottle the game is installed to. In these cases use this format instead:

```
open ~/Applications/CrossOver/<Bottle Name>/<Game Name>.app
```

### Emulated games

There isn't a set formula for emulated games, since the games are all run by different apps. Here is a list for all the emulators we've gotten working so far:

#### Ryujinx

```
open /Applications/Ryujinx.app/Contents/MacOS/Ryujinx </Path/To/Rom/File>

For example, this command opens Metroid Dread for me:

open /Applications/Ryujinx.app/Contents/MacOS/Ryujinx ~/Documents/Gaming/ROMs/Switch/Metroid\ Dread.nsp
```

#### Cemu

```
/Applications/Cemu.app/Contents/MacOS/Cemu -g </Path/To/Rom/File>

For example, this command opens Space Game for me:

/Applications/Cemu.app/Contents/MacOS/Cemu -g ~/Documents/Gaming/ROMs/WiiU/spacegame/space.elf
```

#### Dolphin

```
~/Applications/Dolphin.app/Contents/MacOS/Dolphin </Path/To/Rom/File>

For example, this command opens Metroid Prime Trilogy for me:

~/Applications/Dolphin.app/Contents/MacOS/Dolphin ~/Documents/Gaming/ROMs/Wii/Metroid\ Prime\ Trilogy\ \(USA\).wbfs
```

#### Citra

```
/Applications/Citra/nightly/citra-qt.app/Contents/MacOS/citra-qt -g </Path/To/Rom/File> -f

For example, this command opens Metroid: Samus Returns for me:

/Applications/Citra/nightly/citra-qt.app/Contents/MacOS/citra-qt -g ~/Documents/Gaming/ROMs/3DS/Metroid\ Samus\ Returns.3ds -f
```

#### DeSmuME

```
/Applications/DeSmuME.app/Contents/MacOS/DeSmuME </Path/To/Rom/File>

For example, this command opens Metroid Prime Hunters in DeSuME for me:

/Applications/DeSmuME.app/Contents/MacOS/DeSmuME ~/Documents/Gaming/ROMs/NDS/Metroid\ Prime\ Hunters.nds
```

#### AetherSX2

```
/Applications/AetherSX2.app/Contents/MacOS/AetherSX2 "</Path/To/Rom/File>"

For example, this command opens Red Dead Revolver in AetherSX2 for me:

/Applications/AetherSX2.app/Contents/MacOS/AetherSX2 "~/Documents/Gaming/ROMs/PS2/Red Dead Revolver/Red Dead Revolver.iso"
```

#### Xemu

```
Waiting for an xbox game to download...
```

#### OpenEmu

Note: Launching games in OpenEmu from Phoenix has some weird issues:
- You will be unable to quit OpenEmu until you quit Phoenix
- You may have to give Phoenix permission to monitor keyboard input
- You may not be able to use certain cores. For example, I was unable to get the PSX core working

Because of these issues, I would recommend using standalone emulators with Phoenix rather than OpenEmu, but if you still want to use it, here is the format to use:

```
/Applications/OpenEmu.app/Contents/MacOS/OpenEmu </Path/To/Rom/File>

For example, this command opens Metroid: Zero Mission for me:

/Applications/OpenEmu.app/Contents/MacOS/OpenEmu ~/Documents/Gaming/ROMs/GBA/Metroid\ -\ Zero\ Mission\ \(USA\).gba
```