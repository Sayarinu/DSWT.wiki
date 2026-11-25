DSWT is a patch. It changes your own copy of the game; no game files are included.

## What you need

- **A dump of your own cartridge**: the US version of Platinum, Diamond, Pearl, HeartGold or SoulSilver, or a language listed on **[Language Support](Language-support)**. Black, White, Black 2 and White 2 (USA/Europe) are supported from the next release after v0.2.0; patched Gen V games run in DS mode only, which is melonDS's default.

  Trimmed dumps work. DSWT Patcher tells you if your version isn't supported.
- **melonDS 1.1.** The patched game is tested in melonDS only. To trade on a DSi or 3DS, use the **[DS Companion](DS-Companion)** instead.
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
