DSWT is a patch. It changes your own copy of the game; no game files are included.

## What you need

- **A dump of your own cartridge** that DSWT supports:

  | Game | Version |
  |---|---|
  | Pokémon Platinum | English (US Rev 0 or Rev 1, or European), French, German, Italian, Spanish, Japanese or Korean |
  | Pokémon Diamond or Pearl | English (US or European), French, German, Italian or Spanish, all Rev 5, or Korean |
  | Pokémon HeartGold or SoulSilver | English (US or European), French, German, Italian, Spanish, Japanese or Korean |

  Trimmed dumps work. Other versions and languages are recognised, but not supported yet.
- **melonDS 1.1.** Physical DS hardware isn't supported yet.
- **DSWT Patcher** for your computer, from the **[latest release](https://github.com/Sayarinu/DSWT/releases/latest)**.

Other patching tools such as Flips don't work: DSWT Patcher unpacks part of your ROM before patching.

## Patch your game

1. Back up your save file.
2. Open DSWT Patcher, choose your ROM and save the patched copy. It checks your ROM, explains any problem and verifies the result. Your original file is never changed.
3. Give the patched ROM the same name as your save, then open it in melonDS. melonDS finds a save by name: `Platinum.nds` uses `Platinum.sav`.

## First launch

The apps aren't code-signed:

- **Windows:** if SmartScreen warns you, choose **More info → Run anyway**.
- **macOS** (Apple silicon): Control-click the app, choose **Open**, then confirm.
- **Linux:** mark `DSWT Patcher` as executable, then run it.

`SHA256SUMS` on the release page lists every file's checksum.

**Next:** [Trading](Trading)
